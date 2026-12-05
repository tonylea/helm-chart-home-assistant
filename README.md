# Home Assistant Helm Chart

![Downloads](https://img.shields.io/github/downloads/tonylea/helm-chart-home-assistant/total)

Deploys [Home Assistant](https://www.home-assistant.io) from its [official container image](https://github.com/home-assistant/core/pkgs/container/home-assistant).

## Values

| Value | Default | Notes |
| --- | --- | --- |
| `image.repository` | `ghcr.io/home-assistant/home-assistant` | |
| `image.tag` | the chart's `appVersion` | |
| `database.existingSecret` | none | Secret holding a PostgreSQL URL; without it, SQLite |
| `database.secretKey` | `uri` | |
| `extraConfig` | none | Added to `configuration.yaml`, which is overwritten on every start |
| `metrics.enabled` | `false` | The metrics endpoint needs no login |
| `persistence.size` | `5Gi` | |
| `persistence.storageClass` | the cluster's default | |
| `backups.volume` | none | Any Kubernetes volume source; without it, backups stay in `/config` |
| `podAnnotations` | none | |
| `nodeSelector` | none | |
| `resources` | none | |
| `httpRoute.enabled` | `false` | |
| `httpRoute.parentRefs` | none | |
| `httpRoute.hostnames` | none | |

## Usage

```sh
helm repo add home-assistant https://tonylea.github.io/helm-chart-home-assistant
helm install home-assistant home-assistant/home-assistant --values my-values.yaml
```

An example `my-values.yaml`:

```yaml
database:
  existingSecret: home-assistant-db
backups:
  volume:
    nfs:
      server: nas.example.com
      path: /exports/home-assistant-backups
httpRoute:
  enabled: true
  parentRefs:
    - name: gateway
      namespace: gateway-system
  hostnames:
    - home-assistant.example.com
```

The `httpRoute` address only works once Home Assistant trusts the proxy.
Do the first setup through `kubectl port-forward service/home-assistant 8123:8123`, and add the proxy under Settings > System > Network.

## Development

Pull requests run:

- `helm lint --strict`, and the rendered chart checked by kubeconform against Kubernetes 1.37.
- helm-unittest's tests in `tests/`.
- An install with chart-testing in a kind cluster, using the chart's default values.

Commits follow Conventional Commits.
Releases are versioned and tagged automatically from `main`, and published to the Helm repository on this repo's GitHub Pages.
