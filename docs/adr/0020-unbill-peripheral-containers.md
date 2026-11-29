# 0020. Do not send container-info for sidecars and peripheral components

- **Status:** Accepted
- **Date:** 2026-11-28

## Context

[0016](0016-three-nodes.md) and [0017](0017-nats.md) both predicted that the
cluster would go past Grafana Cloud's free 37,944 container hours a month, and
November did: 38,523 by the 28th, at 59 containers (~1,417 hours a day). A
31-day month at that rate is ~43,900, or 116%. Staying inside it needs 51
containers or fewer.

Grafana defines a billable container as one *reported by kube-state-metrics*,
and the usage data source counts it as
`grafanacloud_instance_active_kube_pod_container_info_series`. That count
matches the metered rate exactly (41 in October, 59 now). So the bill follows
what Alloy sends, not what the cluster runs.

Many of the 59 are not worth paying to list. Some are sidecars whose only job
is reloading configuration. Some are helpers that sit beside a main container
in the same DaemonSet pod. Some are components that nothing here depends on.
DaemonSet containers also multiply with every node.

## Decision

**Drop `kube_pod_container_info`, in Alloy before remote write, for these
containers only.** Each is named by namespace and container (or pod), so
anything not named is still billed and still listed.

| Group | Containers | Count |
|---|---|---|
| Configuration reloaders | `monitoring/config-reloader` (5), `nats/reloader` (3), `kube-system/telemetry-config-reloader` (3) | 11 |
| DaemonSet helpers | `kube-system/csi-node-driver-registrar` (3), `kube-system/nrr-status-patcher` (3) | 6 |
| Unused components | `hubble-ui` (2), `hubble-relay` (1), `do-node-agent` (3) | 6 |

**The cluster's main containers all stay:** `cilium-agent`, `coredns`,
`csi-do-plugin`, `konnectivity-agent`, the Sealed Secrets controller, Argo CD,
cert-manager, the Alloy collectors, NATS, and every application container.

Only that one series is dropped. Restart counts, waiting and termination
reasons, resource requests, and cAdvisor's usage for these containers are all
still sent. A crashing reloader still shows up as restarts.

## Consequences

- 36 billed containers, ~26,800 hours in a 31-day month (71%). That leaves
  room for another project before this comes up again.

  > **Measured, after the fact:** deployed 2026-11-29 02:01 UTC (#163).
  > Grafana's active container count fell from 59 to 36 by 02:30, once the
  > 15-minute activity window had passed. The hourly billed increments went
  > +59.0, then +45.2 for the hour of the switch, then +36.0. Restart counts
  > and cAdvisor usage for the dropped containers kept arriving.
- Grafana's Kubernetes app lists containers from this series, so it will not
  list these 23. Their pods, restarts and resource usage still appear. No alert
  or dashboard in this repository reads the series.
- The list is explicit. A new sidecar is billed until it is added to the list,
  which is the safe direction to fail in.
- A container renamed upstream (a chart or DOKS update) quietly starts being
  billed again. The usage data source would show the rise.
- Grafana's billing rule is not a contract. If it changes to count other
  kube-state-metrics series, the drop stops working. The usage data source
  would show that the same day.

## Alternatives considered

- **All of `kube-system` except the Sealed Secrets controller** (25 containers,
  to 34). The deepest cut, but it takes Cilium, CoreDNS and CSI out of the
  container list as well. Those are the components whose failure would take
  the site down.
- **Stopping the reloader sidecars instead of filtering them** (8, to 51). That
  is exactly the limit with no margin, and it gives up live config reload
  rather than telemetry nobody reads.
- **`namespacesDenylist: [kube-system]` on kube-state-metrics.** Drops every
  object in the namespace, including restarts and pod status.
- **A paid plan.** The overage itself is small (~6,000 hours at under 0.001
  USD), but it means leaving the free plan, and the free tier is part of why
  [0010](0010-observability-grafana-cloud.md) chose this backend.
