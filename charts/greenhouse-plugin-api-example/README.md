<!--
SPDX-FileCopyrightText: 2026 SAP SE or an SAP affiliate company and Greenhouse contributors
SPDX-License-Identifier: Apache-2.0
-->

# greenhouse-plugin-api-example

An example for the Greenhouse Plugin API. The chart creates three PluginPresets that are connected with references, as described in [Connecting Plugins with References](https://cloudoperators.github.io/greenhouse/docs/user-guides/plugin/plugin-integration/).

| PluginPreset | Clusters | Reference |
|--------------|----------|-----------|
| `kube-monitoring` | Every cluster selected by `clusterSelector`. | None. Prometheus runs with a Thanos sidecar that is exposed through a LoadBalancer Service. |
| `perses` | Every cluster selected by `clusterSelector`. | n:n. Reads the ServiceMonitor labels from the `kube-monitoring` PluginPreset, so the Prometheus on the same cluster scrapes Perses. |
| `thanos-global` | The cluster set in `thanosGlobal.clusterName`. | 1:n. Collects the sidecar address of every `kube-monitoring` Plugin into `thanos.query.stores`. |

When another cluster gets the labels from `clusterSelector`, Greenhouse installs kube-monitoring and Perses on it and adds its sidecar to the global Thanos Query.

## Prerequisites

- The feature flags for expressions and references are enabled, see the Prerequisites of the guide linked above.
- The PluginDefinitions `kube-monitoring`, `perses` and `thanos` exist in the organization, for example from a Catalog on [greenhouse-extensions](https://github.com/cloudoperators/greenhouse-extensions).
- The clusters support Services of type LoadBalancer and run a DNS controller that creates a record from the annotation set in `kubeMonitoring.thanosSidecar.hostnameAnnotation`.
- The cluster of the global Thanos Query can reach these hostnames on port 10901.

The global Thanos Query talks to the sidecars over plain gRPC, without TLS and without authentication. This keeps the example small and is meant for demos only.

## Installation

Install the chart into the namespace of the organization:

```sh
helm install plugin-api-example oci://ghcr.io/cloudoperators/greenhouse-helm/charts/greenhouse-plugin-api-example \
  -n <organization> \
  --set global.supportGroup=<team> \
  --set clusterSelector.matchLabels.cluster-type=observability \
  --set thanosGlobal.clusterName=<cluster>
```

The defaults expect [external-dns](https://github.com/kubernetes-sigs/external-dns) on the clusters. On Gardener shoots with the `shoot-dns-service` extension the values look like this:

```yaml
kubeMonitoring:
  thanosSidecar:
    hostname: thanos.${global.greenhouse.clusterName}.<domain of the shoots>
    hostnameAnnotation: dns.gardener.cloud/dnsnames
    annotations:
      dns.gardener.cloud/class: garden
```

All values are described in [values.yaml](values.yaml).
