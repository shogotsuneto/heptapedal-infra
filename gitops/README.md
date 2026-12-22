# gitops

What Argo CD reconciles. Terraform's responsibility inside the cluster ends at
one root Application; everything here arrives through git
([ADR 0006](../docs/adr/0006-gitops-argo-cd-app-of-apps.md)).

```
root/         two child Applications — the only thing the root Application syncs
platform/     add-ons every cluster gets: Sealed Secrets, cert-manager, the
              shared Gateway, Alloy
apps/         one directory per application
```

## Ordering

`root/` carries sync waves, so the tree comes up in dependency order:

| Wave | Application | Why |
|---|---|---|
| 0 | `platform` | certificates and a Gateway must exist first |
| 1 | `apps` | an application with nothing to route to it is not useful |

Argo CD assesses an Application's health, so wave 1 does not start until the
platform Application reports Healthy — not merely until it has been created.

Ordering *within* the platform bundle is the bundle's own business, expressed
with waves on its members: namespaces, then Sealed Secrets, then the values it
decrypts, then cert-manager, then the Gateway.

## Secrets

Encrypted `SealedSecret` manifests are committed here, alongside whatever
consumes them ([ADR 0007](../docs/adr/0007-secrets-sealed-secrets.md)). The
controller runs in `kube-system` as `sealed-secrets-controller` — kubeseal's
defaults — so sealing needs no flags:

```bash
kubectl create secret generic NAME -n NAMESPACE \
  --dry-run=client -o yaml --from-literal=key=value \
  | kubeseal --format yaml \
  | kubectl annotate --local -f - -o yaml \
      argocd.argoproj.io/sync-wave=1 \
      argocd.argoproj.io/sync-options=SkipDryRunOnMissingResource=true \
  > gitops/.../NAME.yaml
```

Annotate **after** `kubeseal`: doing it before puts the annotations in
`spec.template`, where they apply to the decrypted Secret rather than to the
`SealedSecret` Argo CD is scheduling.

Anything the *decrypted* Secret needs takes the opposite route — add it before
`kubeseal`, which copies the input's metadata into `spec.template`. Argo CD's
repository credentials are found by such a label, so `ghcr-registry` below is
labelled first and annotated after.

Both annotations are required. The wave keeps sealed values ahead of what
consumes them. `SkipDryRunOnMissingResource` matters only on a cluster built
from nothing, where Argo CD validates every task before any wave runs — so the
`SealedSecret` is checked against a CRD the wave-0 controller has not installed
yet, and the bundle fails validation before wave 0 can run.

Default scoping binds each ciphertext to one namespace **and** name, so the
`-n` and `NAME` above are part of what is encrypted: renaming either means
resealing.

Two rules carry over from the ADR:

- **The ciphertext is never a value's only copy.** Every sealed value is
  retrievable or reissuable from the service that owns it; anything without such
  a home gets one *before* it is sealed. The table below is where that home is
  written down — the files say *what* to reseal, not *where the value comes
  from*.
- **The sealing keys are not backed up.** Losing them costs a re-seal, not data
  — which is only true while the rule above holds.

### Where each value comes from

| Sealed Secret | Namespace / name | Value from |
|---|---|---|
| `platform/cert-manager-do-token.sealed.yaml` | `cert-manager` / `digitalocean-dns` | DigitalOcean → API → Tokens. Scoped to `domain:read`, `domain:create`, `domain:delete` — see [platform/README](platform/README.md#its-digitalocean-token) |
| `platform/grafana-cloud.sealed.yaml` | `monitoring` / `grafana-cloud` | Grafana Cloud's Kubernetes Monitoring configuration wizard, which emits both instance IDs and mints the token — see [platform/README](platform/README.md#telemetry) |
| `platform/ghcr-registry.sealed.yaml` | `argocd` / `ghcr-charts` | GitHub → Settings → Developer settings → Tokens (classic), `read:packages` — see [the GHCR token](#the-ghcr-token) |
| `apps/heptapedal/app-secrets.sealed.yaml` | `hepta` / `app-secrets` | `DATABASE_URL` from `tofu -chdir=terraform/platform output -raw database_url`; the Supabase values from the Supabase console — see [apps/README](apps/README.md#sealing-it); `TURNSTILE_SECRET_KEY` from Cloudflare → Turnstile, where it can be shown again or rotated — see [apps/README](apps/README.md#the-bot-check) |
| `apps/heptapedal/ghcr.sealed.yaml` | `hepta` / `ghcr` | The same classic PAT — second copy, for the nodes rather than for rendering; see [the GHCR token](#the-ghcr-token) |
| `apps/orderassist/orderassist-core.sealed.yaml` | `orderassist` / `orderassist-core` | `DATABASE_URL` from `tofu -chdir=terraform/platform output -raw orderassist_database_url`; `STAFF_PASSWORD` from the operator's password manager — see [apps/README](apps/README.md#sealing-its-secrets); `TURNSTILE_SECRET_KEY` from Cloudflare → Turnstile, where it can be shown again or rotated — see step 11 there |
| `apps/orderassist/orderassist-voice-agent.sealed.yaml` | `orderassist` / `orderassist-voice-agent` | `OPENAI_API_KEY` from the OpenAI platform |
| `apps/orderassist/orderassist-conversation-key.sealed.yaml` | `orderassist` / `orderassist-conversation-key` | Generated in the pipeline; replacing it costs only the conversations under way — see [apps/README](apps/README.md#where-its-values-come-from) |
| `apps/orderassist/orderassist-nats-core.sealed.yaml`, `orderassist-nats-voice-agent.sealed.yaml` | `orderassist` / `orderassist-nats-core`, `orderassist-nats-voice-agent` | Generated in the pipeline; replaced with a new key, as for any application's NATS user ([platform/README](platform/README.md#adding-an-application)) |
| `apps/orderassist/ghcr.sealed.yaml` | `orderassist` / `ghcr` | The same classic PAT — third copy; see [the GHCR token](#the-ghcr-token) |

Every `SealedSecret` committed here gets a row. A row without a recoverable
source is the invariant being broken.

### The GHCR token

One classic PAT with `read:packages` is sealed three times, because a Secret
belongs to one namespace: for Argo CD to render the charts (`argocd` /
`ghcr-charts`), and for the nodes to pull each application's images (`hepta` /
`ghcr`, `orderassist` / `ghcr`). Rotating it means resealing all three, and this
does that in one paste. Regenerating the token on GitHub changes its value, so
that needs it too.

Issue the token (GitHub → Settings → Developer settings → Tokens (classic)),
then paste this into zsh from the repository root, with `kubectl` pointing at
the cluster. It asks for the token once:

```zsh
(
  setopt pipe_fail
  apps=(heptapedal:hepta orderassist:orderassist)
  files=(gitops/platform/ghcr-registry.sealed.yaml gitops/apps/${^apps%%:*}/ghcr.sealed.yaml)
  trap 'rm -f ${^files}.new; [[ -n $sealed ]] || echo "FAILED; no file changed"' EXIT

  seal() {
    kubeseal --format yaml \
      | kubectl annotate --local -f - -o yaml \
          argocd.argoproj.io/sync-wave=$1 \
          argocd.argoproj.io/sync-options=SkipDryRunOnMissingResource=true \
      > $2.new \
      && kubeseal --validate < $2.new
  }

  read -rs 'token?GHCR token: '; echo
  [[ -n $token ]] || exit 1
  curl -sSf -o /dev/null -K - \
    'https://ghcr.io/token?service=ghcr.io&scope=repository:shogotsuneto/monorepo-public/charts/heptapedal-app:pull' \
    <<<"user = \"shogotsuneto:$token\"" || exit 1

  kubectl create secret generic ghcr-charts -n argocd \
    --dry-run=client -o yaml \
    --from-literal=name=ghcr-charts \
    --from-literal=url=ghcr.io/shogotsuneto \
    --from-literal=type=helm \
    --from-literal=enableOCI=true \
    --from-literal=username=shogotsuneto \
    --from-literal=password="$token" \
    | kubectl label --local -f - -o yaml \
        argocd.argoproj.io/secret-type=repo-creds \
    | seal 1 $files[1] || exit 1

  for app in $apps; do
    kubectl create secret docker-registry ghcr -n ${app#*:} \
      --dry-run=client -o yaml \
      --docker-server=ghcr.io \
      --docker-username=shogotsuneto \
      --docker-password="$token" \
      | seal 0 gitops/apps/${app%%:*}/ghcr.sealed.yaml || exit 1
  done

  for f in $files; do mv $f.new $f || exit 1; done
  sealed=1
  echo "sealed:"; print -l $files
)
```

It stops before sealing if GHCR refuses the token, and replaces the files only
once all three are sealed and the controller has confirmed it can decrypt them.
The parentheses keep the token and the helper out of your shell. A new
application with private images is one more `directory:namespace` in `apps`.

Commit the three files together. Once merged and synced, the three Secrets
should hold the same token, so this should print the same digest three times:

```zsh
(
  digest() { shasum -a 256 | cut -c1-12; }
  kubectl get secret ghcr-charts -n argocd -o json | jq -j '.data.password | @base64d' | digest
  for ns in hepta orderassist; do
    kubectl get secret ghcr -n $ns -o json \
      | jq -j '.data[".dockerconfigjson"] | @base64d | fromjson | .auths["ghcr.io"].password' | digest
  done
)
```

The sealed files cannot answer that: sealing is randomised, so the same token
sealed twice gives two different ciphertexts.

**When the token stops working**, running pods carry on. What fails is the next
chart version (the Application's sync status turns `Unknown`, with `403: denied`
from `helm registry login`) and any pod landing on a node without its image
(`ImagePullBackOff`). If an Application still shows the error after the new
token has synced, refresh it:

```bash
kubectl -n argocd annotate application NAME argocd.argoproj.io/refresh=hard
```

### What a rebuilt cluster does

A new cluster has new sealing keys, so every `SealedSecret` in this repository
becomes undecryptable at once. That is handled, not merely survived.

Argo CD assesses `SealedSecret` health: the controller sets `Synced=False` when
it cannot decrypt, which Argo CD reports as **Degraded** with the controller's
own message. Because the sealed values sit in their own sync wave, ahead of
everything that consumes them, the wave never completes and **nothing after it
deploys at all**.

#### Where that behaviour comes from

It needs no configuration, contrary to a common assumption — but the chain has
two halves, and reading only the Argo CD half does not explain it. Links pinned
to the versions actually deployed.

**1. The controller writes the condition.** On a failed unseal it sets `Synced`
to `False` with the error as the message:

```go
} else {
    status = corev1.ConditionFalse
    cond.Message = unsealError.Error()
}
```

[`updateSealedSecretStatus`, sealed-secrets v0.39.1](https://github.com/bitnami-labs/sealed-secrets/blob/v0.39.1/pkg/controller/controller.go)
· [`Synced` condition type](https://github.com/bitnami-labs/sealed-secrets/blob/v0.39.1/pkg/apis/sealedsecrets/v1alpha1/types.go)

That is gated on `--update-status`, which
[defaults to true](https://github.com/bitnami-labs/sealed-secrets/blob/v0.39.1/cmd/controller/main.go)
("stable; enabled by default since v0.17.0"). The chart's `updateStatus` is set
explicitly in `platform/sealed-secrets.yaml` rather than left to that default,
because turning it off would silently cost the Degraded signal.

**2. Argo CD reads it**, through a check bundled in its binary rather than
configured:

[`bitnami.com/SealedSecret/health.lua`, Argo CD v3.5.2](https://github.com/argoproj/argo-cd/blob/v3.5.2/resource_customizations/bitnami.com/SealedSecret/health.lua)
· [its tests](https://github.com/argoproj/argo-cd/blob/v3.5.2/resource_customizations/bitnami.com/SealedSecret/health_test.yaml)
— which assert the Degraded case with `no key could decrypt secret`, so this
behaviour is fixed upstream rather than incidental.

Bundled, not configured:
[`//go:embed all:*`](https://github.com/argoproj/argo-cd/blob/v3.5.2/resource_customizations/embed.go)
and [`GetHealthScript`](https://github.com/argoproj/argo-cd/blob/v3.5.2/util/lua/lua.go),
which consults `argocd-cm` first and falls back to the bundled script "if not
found in the ResourceOverrides at all". The ConfigMap *overrides* a bundled
check; it does not enable one.

Note the embedding means there is no file to find on the pod — only source, or
behaviour.

**Checking it on the cluster instead:** `argocd-cm` here defines no
`resource.customizations` at all, and a `SealedSecret` still reports health in
`argocd app get platform`. Corrupting one temporarily flips it to Degraded with
the controller's message — both halves of the chain in one observation.

So a rebuild stops exactly where a human is needed, naming each secret that
needs attention — rather than bringing up a platform whose pieces quietly do not
work.

**Do not clear the stale `SealedSecret`s before rebuilding.** They are doing two
jobs: they are the list of what must be resealed, and they are the gate that
stops a half-working platform from coming up. Removing them removes the gate and
leaves each consumer to fail in its own way — a missing Secret surfaces as a Pod
stuck on `CreateContainerConfigError`, or a controller that starts cleanly and
silently cannot do its work.

Reseal each file in place — same namespace, same name, so the scoping still
matches — commit, and the stall clears itself.

## Adding to it

A platform add-on is a file in `platform/`. An application is a directory in
`apps/`. Neither needs a Terraform change, and neither needs cloud credentials —
which is most of the point.

Both directories sync with `recurse: true`, so subdirectories are picked up
without editing the parent.
