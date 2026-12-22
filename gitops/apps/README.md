# apps

One directory per application.

Each holds an Argo CD `Application` pointing at the OCI chart the application
repository publishes, pinned to an immutable version, plus its production values
([ADR 0011](../../docs/adr/0011-artifact-distribution-ghcr.md)).

Its `SealedSecret`s live in the same directory, on an earlier sync wave than the
Application that consumes them — the same shape as
[`../platform`](../platform/README.md), and for the same reason: on a rebuild
every seal is stale, and the wave should stop there rather than let the
application deploy into a cluster where its `DATABASE_URL` does not exist.

The failure modes are worth knowing apart:

| Stale | Symptom |
|---|---|
| the application's own `SealedSecret` | wave stops, `SealedSecret` Degraded with the controller's message |
| the GHCR registry credential (#10, in `platform/`) | the Application cannot render its chart — a *source* error, not a health one |
| a key the chart requires, missing from a seal | the pod reading it stays at `CreateContainerConfigError`, naming the key — for the migration Job that holds PreSync, so nothing rolls out |

Adding a second service is a directory here — no Terraform, no cloud
credentials. That is the property [ADR 0006](../../docs/adr/0006-gitops-argo-cd-app-of-apps.md)
is buying.

## heptapedal

| Wave | What |
|---|---|
| -1 | `hepta` namespace |
| 0 | `app-secrets`, `agent-auth-secrets`, and the `ghcr` pull credential |
| 1 | `heptapedal-embeddings` — the app reaches it at `embeddings.hepta.svc:80` |
| 2 | `heptapedal-app` |

Each Application pins an immutable chart version rather than a moving tag
([ADR 0011](../../docs/adr/0011-artifact-distribution-ghcr.md)). The two charts
are released independently — the application's moves without the embeddings
service's — so their versions need not match, and are not restated here. They
also come from different places: the application's from
[monorepo-public](https://github.com/shogotsuneto/monorepo-public), under
`ghcr.io/shogotsuneto/monorepo-public`, and the embeddings service's still from
what the previous repository published under `ghcr.io/shogotsuneto`. The
published charts already point `image.repository`/`tag` at GHCR, so the values
here do not restate them.

### Why the Secret's wave is not merely tidy

The chart's migration Job is a Helm hook (`pre-install,pre-upgrade`), which Argo
CD runs as **PreSync** — before the Application's own resources exist. It reads
`DATABASE_URL` from the Secret, so it reads from a Secret that its own sync has
not created and never will.

The Secret therefore has to be in place before the child Application starts
syncing at all. Putting it in *this* bundle at wave 0, with the Application at
wave 1, is what arranges that: waves here are the parent's, so wave 0 completes
— the `SealedSecret` decrypted and reporting healthy — before the Application
resource is even created.

Sealing it into the application's own directory would be too late, because by
then PreSync has already run.

### Sealing it

Keys become environment variable names verbatim. The Deployment takes the whole
Secret with `envFrom`. Since chart 0.3.5 it also names each key it cannot run
without (`secretKeyRef`): `DATABASE_URL`, `SUPABASE_URL` and
`SUPABASE_PUBLISHABLE_KEY`, plus `TURNSTILE_SECRET_KEY` once `turnstileSiteKey`
is set. The migration Job reads only `DATABASE_URL`, also by name. A key missing
from the seal therefore shows up as `CreateContainerConfigError`, naming the
key, rather than as the application failing at startup.

```bash
kubectl create secret generic app-secrets -n hepta \
  --dry-run=client -o yaml \
  --from-literal=DATABASE_URL="$(tofu -chdir=terraform/platform output -raw database_url)" \
  --from-literal=SUPABASE_URL="$SUPABASE_URL" \
  --from-literal=SUPABASE_PUBLISHABLE_KEY="$SUPABASE_PUBLISHABLE_KEY" \
  --from-literal=TURNSTILE_SECRET_KEY="$TURNSTILE_SECRET_KEY" \
  | kubeseal --format yaml \
  | kubectl annotate --local -f - -o yaml \
      argocd.argoproj.io/sync-wave=0 \
      argocd.argoproj.io/sync-options=SkipDryRunOnMissingResource=true \
  > gitops/apps/heptapedal/app-secrets.sealed.yaml
```

`database_url` is already `app_user` over the VPC's private host with
`sslmode=require`; the database firewall trusts the cluster by UUID, so nothing
further is needed to reach it.

`TURNSTILE_SECRET_KEY` is the bot check's; see the next section. Leaving it out
of a reseal is loud rather than silent: `turnstileSiteKey` is set, so the chart
requires the key, and new pods stop at `CreateContainerConfigError` until it is
back.

### The bot check

The application puts a Cloudflare **Turnstile** challenge on sign-up,
password reset and login (heptapedal#126). Sign-up and reset each make Supabase
send an email through Resend. A bot posting random addresses mailed strangers
and used up the Resend quota, and Supabase's per-IP limits cannot catch it
because GoTrue only ever sees the application's IP.

It takes two values from one Turnstile widget:

| Value | Where | Secret? |
|---|---|---|
| site key | `turnstileSiteKey` in [`heptapedal/app.yaml`](heptapedal/app.yaml) | no. It is rendered into every page that shows the widget |
| secret key | `TURNSTILE_SECRET_KEY` in `app-secrets` | yes. Only the server sends it, to Cloudflare's `siteverify` |

The check is on exactly when `turnstileSiteKey` is set. The chart then requires
`TURNSTILE_SECRET_KEY` by name, so a missing seal stops the new pod rather than
running it unprotected. The old pod keeps serving meanwhile.

**Creating the widget.** Cloudflare dashboard → Turnstile → Add widget. Hostname
`heptapedal.com`, mode Managed. Cloudflare shows both keys. The secret key's
home is Cloudflare itself, where it can be shown again or rotated, so nothing
here needs backing up.

**Sealing the secret key** into the existing `app-secrets`, without resealing
the other keys. `--merge-into` keeps the file's annotations and the other
ciphertexts:

```bash
read -rs TURNSTILE_SECRET_KEY   # paste, then Enter
kubectl create secret generic app-secrets -n hepta \
  --dry-run=client -o yaml \
  --from-literal=TURNSTILE_SECRET_KEY="$TURNSTILE_SECRET_KEY" \
  | kubeseal --format yaml --merge-into gitops/apps/heptapedal/app-secrets.sealed.yaml
unset TURNSTILE_SECRET_KEY
grep -E '^\s+TURNSTILE_SECRET_KEY:' gitops/apps/heptapedal/app-secrets.sealed.yaml
```

Commit the seal together with `turnstileSiteKey`. The `SealedSecret` is wave 0
and the Application wave 2, so the key is in place before the chart asks for
it. Setting the site key in an earlier commit than the seal is the order that
fails.

**Checking it after sync.** `/signup`, `/forgot-password` and `/login` show the
widget, with the button disabled until it passes. Blocked submissions are
logged at `WARN` as `… blocked by captcha: …`:

```bash
kubectl -n hepta logs deploy/app | grep 'blocked by captcha'
```

**Rotating.** Rotate the secret key in Cloudflare, seal the new one with the
command above, and commit. The environment is read at start, so restart once
it has synced:

```bash
kubectl -n hepta rollout restart deployment/app
```

**Turning it off.** Remove `turnstileSiteKey`. The sealed key can stay. Without
the site key the chart doesn't read it.

### The pull credential

Both images are private packages, so every pod spec needs a credential —
including the migration Job's, which is the one that fails confusingly
(see above). It is wave 0 for the same reason `app-secrets` is: PreSync pulls
an image before this Application's resources exist.

It holds the same token Argo CD renders charts with. To seal every copy at once,
see [the GHCR token](../README.md#the-ghcr-token).

### agent-auth's Secret

With `oauth.enabled`, the chart also runs agent-auth — the OAuth authorization
server ChatGPT signs in through (heptapedal#84) — and its own migration Job,
another PreSync hook. That Job reads `agent-auth-secrets`, so the Secret is
wave 0 for exactly the reason `app-secrets` is.

The two services share no secret. agent-auth's holds only what is agent-auth's:

| Key | What | Its home |
|---|---|---|
| `AGENT_AUTH_DATABASE_URL` | `agent_auth_user` over the VPC's private host | Terraform state; the role's password can be reset in the console |
| `AGENT_AUTH_SIGNING_KEY` | P-256 private key, PKCS#8 PEM; signs every access token | none — see below |

The Supabase URL it also needs is read from `app-secrets` by the chart, so it is
not restated here.

Prerequisites, both from [`terraform/platform`](../../terraform/platform/README.md#agent-auths-database):
the database and role, with `sql/agent-auth.sql` run against them, and the
`agent-auth` DNS record.

```bash
kubectl create secret generic agent-auth-secrets -n hepta \
  --dry-run=client -o yaml \
  --from-literal=AGENT_AUTH_DATABASE_URL="$(tofu -chdir=terraform/platform output -raw agent_auth_database_url)" \
  --from-file=AGENT_AUTH_SIGNING_KEY=<(openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256) \
  | kubeseal --format yaml \
  | kubectl annotate --local -f - -o yaml \
      argocd.argoproj.io/sync-wave=0 \
      argocd.argoproj.io/sync-options=SkipDryRunOnMissingResource=true \
  > gitops/apps/heptapedal/agent-auth-secrets.sealed.yaml
```

The key is generated inside the pipeline, so it never touches the disk.
`genpkey` writes PKCS#8 (`-----BEGIN PRIVATE KEY-----`), which is the format
agent-auth expects; `ecparam -genkey` would write SEC1 and is not a substitute.

Check that both keys made it in:

```bash
grep -E '^\s+AGENT_AUTH_' gitops/apps/heptapedal/agent-auth-secrets.sealed.yaml
```

#### The signing key has no other copy, deliberately

That looks like the one thing [ADR 0007](../../docs/adr/0007-secrets-sealed-secrets.md)
forbids: a sealed value that is its own only copy. It is not, because losing the
key is not a loss. Replacing it is the documented rotation:

- hepta refetches agent-auth's JWKS when it sees an unknown `kid`
- access tokens signed with the old key fail, and they live 10 minutes
- grants and refresh tokens are rows in `agent_auth`, not signatures, so they
  survive; each client's next refresh gets a token from the new key

So a rebuild that loses the sealing key costs connected apps at most ten
minutes, and nobody has to reconnect. Generating a fresh key is the recovery,
and a backup would be a second place for a signing key to leak from, without
saving anything.

**To rotate,** run the command above again, commit, and restart agent-auth once
it has synced. The environment is read at start, so a Secret change alone does nothing:

```bash
kubectl -n hepta rollout restart deployment/agent-auth
```

#### Gateway access logs

agent-auth redirects to hepta's `/oauth/consent?authorization_id=…`, and that id
is a bearer secret until it is used or expires, which takes at most 10 minutes.
hepta and agent-auth never log query strings. The Gateway was checked on
2026-10-22:

- **Nothing persisted carries them.** The Gateway is Cilium's in-agent Envoy,
  with `debug=false` and no Hubble flow export. The agent's own log has no
  request lines, so what Alloy ships to Loki has no URLs.
- **Hubble's in-memory ring buffer may.** L7 flows can carry the URL, and they
  are readable through hubble-relay by whoever holds cluster-admin. That buffer
  is volatile, and the id is short-lived and single-use. Anyone who could read
  the buffer could also read the database, so it is accepted.

Re-check if Hubble flow export, or a Gateway access-log setting, is ever turned
on: `kubectl -n kube-system get cm cilium-config -o yaml | grep -iE 'export|access|debug'`.

#### After it syncs

```bash
# agent-auth's metadata, through the Gateway
curl -s https://agent-auth.heptapedal.com/.well-known/oauth-authorization-server

# /mcp now advertises it: a 401 that points at the protected-resource metadata,
# and that document naming agent-auth as its authorization server
curl -si -X POST https://heptapedal.com/mcp | grep -i www-authenticate
curl -s https://heptapedal.com/.well-known/oauth-protected-resource/mcp

# only the four public paths are routed; the consent API stays in-cluster
curl -s -o /dev/null -w '%{http_code}\n' https://agent-auth.heptapedal.com/grants   # 404
```

PAT clients are unaffected: `/mcp` tells the two apart by the `hep_pat_` prefix.

### On the database password specifically

It is generated by DigitalOcean and **is** in Terraform state — that is
unavoidable when Terraform creates the role, and the output is marked
`sensitive` so it does not reach a plan comment or a CI log.

That is consistent with [ADR 0007](../../docs/adr/0007-secrets-sealed-secrets.md)
rather than an exception to it: the invariant is that a sealed value is never
its own only copy, and this one's home is the database itself, where it can be
reset and re-read. The Supabase values have their home in the Supabase console
for the same reason.

## orderassist

A voice ordering assistant: its core and its voice agent, released together as
one chart at `orderassist.heptapedal.com`, with its Square worker, which sends
each confirmed order to Square's sandbox, and its kitchen monitor, the kitchen's
screen of confirmed orders, at `orderassist-kitchen.heptapedal.com`. Its print
worker runs at the restaurant and comes in over `wss://nats.heptapedal.com`.

| Wave | What |
|---|---|
| -1 | `orderassist` namespace |
| 0 | nine Secrets, and the `ghcr` pull credential |
| 1 | `orderassist` |

The chart creates none of what it depends on. From this repository: the
Secrets below, the `ORDERASSIST` account in
[`../platform/nats.yaml`](../platform/nats.yaml), and the database in
[`terraform/platform`](../../terraform/platform/README.md#orderassists-database).
It has no migration Job — the core migrates its database itself when it
starts — so the waves only keep a stale seal from letting it deploy.

### Sealing its Secrets

Before starting: the database applied and `sql/orderassist.sql` run, and the
chart version `app.yaml` pins published. Run everything from the repository
root, with `direnv allow` done, so `kubeseal` reaches this cluster and `tofu`
reads the state.

The commands are for zsh, and every step can be run again: a step either
finishes or leaves the files as they were, and running it again replaces its
Secret with a new one consistently (for the NATS users, the seed and its
public key together). The values are generated or typed inside the pipelines
and never touch the disk; `read -rs` keeps the typed ones out of the shell's
history.

Two helpers. `seal NAME` seals the Secret `kubectl create` pipes into it as
`gitops/apps/orderassist/NAME.sealed.yaml`, in the shape every sealed file here
has, and replaces the file only if sealing succeeded. `set_nkey TAG KEY` puts
the public key on the user in `nats.yaml` whose comment contains `TAG`,
whatever key is there now:

```zsh
seal() {
  setopt local_options pipe_fail
  local out="gitops/apps/orderassist/$1.sealed.yaml"
  if kubeseal --format yaml \
    | kubectl annotate --local -f - -o yaml \
        argocd.argoproj.io/sync-wave=0 \
        argocd.argoproj.io/sync-options=SkipDryRunOnMissingResource=true \
    > "$out.new" && [[ -s "$out.new" ]]; then
    mv "$out.new" "$out" && echo "sealed $1"
  else
    rm -f "$out.new"; echo "$1 NOT sealed; $out unchanged"; return 1
  fi
}

set_nkey() {
  [[ $2 =~ '^U[A-Z0-9]{55}$' ]] || { echo "not a user public key: $2"; return 1; }
  gsed -i "/# .*$1/ s/nkey: [A-Z0-9_]*/nkey: $2/" gitops/platform/nats.yaml
  grep -q "nkey: $2 # .*$1" gitops/platform/nats.yaml && echo "nats.yaml: $1 set" \
    || { echo "nats.yaml: no user tagged $1"; return 1; }
}
```

`set_nkey` uses GNU sed (`gsed`, from Homebrew's `gnu-sed`): on each line of
`nats.yaml` whose comment contains `TAG`, it replaces the key after `nkey: `.

**1. The core's and the voice agent's NATS users.** As
[platform/README](../platform/README.md#adding-an-application) does it, one
user per service: the seed is sealed, and only then does its public key go
into `nats.yaml`, so the two always belong together.

```zsh
for service in core voice-agent; do
  keys=$(nats auth nkey gen user --public)
  kubectl create secret generic "orderassist-nats-$service" -n orderassist \
    --dry-run=client -o yaml \
    --from-literal=nats.nk="$(sed -n 1p <<<"$keys")" \
    | seal "orderassist-nats-$service" \
    && set_nkey "Secret orderassist-nats-$service" "$(sed -n 2p <<<"$keys")"
done
unset keys
```

If a service is refused anyway, NATS's log names the public key the client
sent (`authentication error - Nkey "U…"`), which is the one its sealed seed
belongs to; `set_nkey` with that key repairs it without resealing.

**2. The print worker's NATS user.** A device, as in
[platform/README](../platform/README.md#adding-a-device): its seed is created
where the worker will run and stays there, so it is never sealed. Until it runs
at the restaurant, that is this laptop. The seed is made only if there is none
yet, and its public key is set either way:

```zsh
seed=~/.config/nats/orderassist-print-worker.nk
mkdir -p ~/.config/nats && chmod 700 ~/.config/nats
[[ -s $seed ]] || (umask 077; nats auth nkey gen user --output $seed)
set_nkey 'print worker' "$(nats auth nkey show $seed)"
```

**3. The core's database URL, staff password and Turnstile secret key.** The
password is the one staff sign in to `/staff` with; changing it later signs
every member of staff out. The Turnstile secret key is the one of the widget
whose site key `app.yaml` sets as `core.turnstileSiteKey` (see step 11); with
no site key there, leave it empty. To add the key alone, without typing the
others again, use step 11.

```zsh
url=$(tofu -chdir=terraform/platform output -raw orderassist_database_url)
read -rs 'STAFF_PASSWORD?Staff password: '; echo
read -rs 'TURNSTILE_SECRET_KEY?Turnstile secret key (empty for none): '; echo
if [[ $url == postgresql://* && -n $STAFF_PASSWORD ]]; then
  kubectl create secret generic orderassist-core -n orderassist \
    --dry-run=client -o yaml \
    --from-literal=DATABASE_URL="$url" \
    --from-literal=STAFF_PASSWORD="$STAFF_PASSWORD" \
    ${TURNSTILE_SECRET_KEY:+--from-literal=TURNSTILE_SECRET_KEY=$TURNSTILE_SECRET_KEY} \
    | seal orderassist-core
else
  echo "no database URL or no password; nothing sealed"
fi
unset url STAFF_PASSWORD TURNSTILE_SECRET_KEY
```

**4. The voice agent's OpenAI API key.**

```zsh
read -rs 'OPENAI_API_KEY?OpenAI API key: '; echo
if [[ -n $OPENAI_API_KEY ]]; then
  kubectl create secret generic orderassist-voice-agent -n orderassist \
    --dry-run=client -o yaml \
    --from-literal=OPENAI_API_KEY="$OPENAI_API_KEY" \
    | seal orderassist-voice-agent
else
  echo "no key; nothing sealed"
fi
unset OPENAI_API_KEY
```

**5. The conversation signing key pair.** Ed25519: the core signs each
conversation's token with the private key, and the voice agent, which gets only
the public one, verifies it. Both come from one key generated in the pipeline;
running this again replaces the pair, which ends only the conversations under
way.

```zsh
private=$(openssl genpkey -algorithm ed25519)
if [[ -n $private ]]; then
  kubectl create secret generic orderassist-conversation-key -n orderassist \
    --dry-run=client -o yaml \
    --from-literal=private.pem="$private" \
    --from-literal=public.pem="$(openssl pkey -pubout <<<"$private")" \
    | seal orderassist-conversation-key
fi
unset private
```

**6. The pull credential**, the same classic PAT as heptapedal's. It is sealed
with the other copies, in one paste: see
[the GHCR token](../README.md#the-ghcr-token).

**7. The Square worker's NATS user.** As step 1, for this service alone, so
the core's and the voice agent's keys are left as they are:

```zsh
keys=$(nats auth nkey gen user --public)
kubectl create secret generic orderassist-nats-square-worker -n orderassist \
  --dry-run=client -o yaml \
  --from-literal=nats.nk="$(sed -n 1p <<<"$keys")" \
  | seal orderassist-nats-square-worker \
  && set_nkey "Secret orderassist-nats-square-worker" "$(sed -n 2p <<<"$keys")"
unset keys
```

**8. The Square worker's access token and location.** From the Square
Developer Console: the application's sandbox access token, and the ID of the
sandbox location the orders are created at. The location is not a secret, but
it identifies the account, so it is sealed with the token rather than written
in `app.yaml`.

```zsh
read -rs 'SQUARE_ACCESS_TOKEN?Square sandbox access token: '; echo
read -r 'SQUARE_LOCATION_ID?Square location ID: '
if [[ -n $SQUARE_ACCESS_TOKEN && -n $SQUARE_LOCATION_ID ]]; then
  kubectl create secret generic orderassist-square-worker -n orderassist \
    --dry-run=client -o yaml \
    --from-literal=SQUARE_ACCESS_TOKEN="$SQUARE_ACCESS_TOKEN" \
    --from-literal=SQUARE_LOCATION_ID="$SQUARE_LOCATION_ID" \
    | seal orderassist-square-worker
else
  echo "no token or no location; nothing sealed"
fi
unset SQUARE_ACCESS_TOKEN SQUARE_LOCATION_ID
```

**9. The kitchen monitor's NATS user.** As step 7:

```zsh
keys=$(nats auth nkey gen user --public)
kubectl create secret generic orderassist-nats-kitchen-monitor -n orderassist \
  --dry-run=client -o yaml \
  --from-literal=nats.nk="$(sed -n 1p <<<"$keys")" \
  | seal orderassist-nats-kitchen-monitor \
  && set_nkey "Secret orderassist-nats-kitchen-monitor" "$(sed -n 2p <<<"$keys")"
unset keys
```

**10. The kitchen monitor's password.** The one kitchen screens sign in with;
not the staff password, so a kitchen device never holds that one. Changing it
later signs every kitchen screen out.

```zsh
read -rs 'KITCHEN_PASSWORD?Kitchen password: '; echo
if [[ -n $KITCHEN_PASSWORD ]]; then
  kubectl create secret generic orderassist-kitchen-monitor -n orderassist \
    --dry-run=client -o yaml \
    --from-literal=KITCHEN_PASSWORD="$KITCHEN_PASSWORD" \
    | seal orderassist-kitchen-monitor
else
  echo "no password; nothing sealed"
fi
unset KITCHEN_PASSWORD
```

**11. The PIN form's Cloudflare Turnstile key.** The core asks for a
Turnstile token with every PIN a guest types when it has both keys: the site
key, which is public and set in `app.yaml`, and the secret key, sealed into
`orderassist-core`. With neither it asks for none; with only one it does not
start. So the secret goes in first, and both land in the same commit, where
the sealed key (wave 0) syncs before the chart (wave 1).

In the Cloudflare dashboard, under Turnstile, use a widget whose hostnames
include `orderassist.heptapedal.com` (add it to an existing widget, or add a
widget in Managed mode), and copy its site key and secret key. Then, from the
repository root, add the secret key to the sealed `orderassist-core` without
touching its other keys; `--merge-into` encrypts only the new one, and the
`gsed` drops the `---` it writes at the top:

```zsh
read -rs 'TURNSTILE_SECRET_KEY?Turnstile secret key: '; echo
f=gitops/apps/orderassist/orderassist-core.sealed.yaml
if [[ -n $TURNSTILE_SECRET_KEY ]]; then
  kubectl create secret generic orderassist-core -n orderassist \
    --dry-run=client -o yaml \
    --from-literal=TURNSTILE_SECRET_KEY="$TURNSTILE_SECRET_KEY" \
    | kubeseal --format yaml --merge-into $f \
    && gsed -i '1{/^---$/d}' $f \
    && grep -q '^    TURNSTILE_SECRET_KEY: Ag' $f && echo "merged into orderassist-core"
else
  echo "no key; nothing sealed"
fi
unset TURNSTILE_SECRET_KEY f
```

Then set the site key in `app.yaml`, under `core:`, as
`turnstileSiteKey: <site key>`, and commit both files together. Removing
Turnstile is the other way round: the site key first, and the sealed key in a
later commit, or never.

**Check, then commit** the ten files and `nats.yaml`:

```zsh
grep -c REPLACE_WITH gitops/platform/nats.yaml
grep -E '^    [A-Za-z._]+: Ag' gitops/apps/orderassist/*.sealed.yaml | cut -d: -f1,2
grep 'type:' gitops/apps/orderassist/ghcr.sealed.yaml
for f in gitops/apps/orderassist/*.sealed.yaml; do kubeseal --validate < $f && echo "$f valid"; done
```

The first should print `0`. The second should list, by file: `DATABASE_URL`
and `STAFF_PASSWORD`, with `TURNSTILE_SECRET_KEY` once step 11 is done; `OPENAI_API_KEY`; `private.pem` and `public.pem`;
`nats.nk` four times; `SQUARE_ACCESS_TOKEN` and `SQUARE_LOCATION_ID`;
`KITCHEN_PASSWORD`; and `.dockerconfigjson`. The third should print
`kubernetes.io/dockerconfigjson`, and the loop should call every file valid,
meaning this cluster's controller can decrypt it.

### Where its values come from

None of them is a sealed value's only copy that matters
([ADR 0007](../../docs/adr/0007-secrets-sealed-secrets.md)): each is in the
service that owns it, or is replaced by generating it again.

| Value | Its home |
|---|---|
| `DATABASE_URL` | Terraform state, `orderassist_database_url`; the role's password can be reset in the console |
| `STAFF_PASSWORD` | the operator's password manager; a new one only signs staff out |
| `KITCHEN_PASSWORD` | the operator's password manager; a new one only signs the kitchen screens out |
| `TURNSTILE_SECRET_KEY` | the Cloudflare dashboard, under Turnstile, where the widget's secret key can be rotated |
| `OPENAI_API_KEY` | the OpenAI platform, where a new key is issued |
| `SQUARE_ACCESS_TOKEN`, `SQUARE_LOCATION_ID` | the Square Developer Console, where the token can be replaced |
| the conversation key pair | none: regenerating it ends the conversations under way, whose tokens it signed, and nothing else |
| the NATS seeds | none: a new seed and its public key in `nats.yaml`, as for heptapedal's |
| the print worker's seed | the device it runs on, never sealed |
| `ghcr` | the classic PAT, as heptapedal's |

### After it syncs

```zsh
kubectl -n orderassist get pods
curl -s https://orderassist.heptapedal.com/healthz
curl -si --http1.1 https://orderassist.heptapedal.com/ws \
  -H 'Connection: Upgrade' -H 'Upgrade: websocket' \
  -H 'Sec-WebSocket-Version: 13' -H 'Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==' | head -1
kubectl -n orderassist get httproute orderassist -o jsonpath='{.status.parents[0].conditions[*].type}'
kubectl -n orderassist logs deploy/orderassist-square-worker | tail -3
curl -s https://orderassist-kitchen.heptapedal.com/healthz
kubectl -n orderassist get httproute orderassist-kitchen-monitor -o jsonpath='{.status.parents[0].conditions[*].type}'
kubectl -n orderassist logs deploy/orderassist-kitchen-monitor | tail -3
```

The core, the voice agent, the Square worker and the kitchen monitor should be
Running and Ready; the Square worker's log should end with `consuming orders.confirmed
from ORDERS as square`; `/healthz` should
answer `{"nats":"ok","postgres":"ok"}`; a WebSocket opened on `/ws` without a
conversation token should be refused with 403 by the voice agent (a plain GET
there gets 404, since it serves only the WebSocket); and both routes should be
`Accepted` and `ResolvedRefs`. The kitchen monitor's `/healthz` should answer
`ok`, and its log should have a `reading … from …` line for each of `ORDERS` and
`ORDER_EVENTS`.

A core that cannot reach NATS or Postgres keeps retrying and answers
`/healthz` with 503, so the first thing to read is its log:
`kubectl -n orderassist logs deploy/orderassist-core`.
