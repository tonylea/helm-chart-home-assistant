# Home Assistant Helm Chart

![Downloads](https://img.shields.io/github/downloads/tonylea/helm-chart-home-assistant/total)

Deploys [Home Assistant](https://www.home-assistant.io), open source home automation, from its [official container image](https://github.com/home-assistant/core/pkgs/container/home-assistant), which is the image the project's installation docs use.

The chart runs one replica with the `Recreate` strategy, because the `/config` volume is ReadWriteOnce and only one Home Assistant can use it.
Home Assistant keeps its data in `/config`, on a PersistentVolumeClaim the chart creates.
The image uses s6-overlay, so the pod runs as root with a writeable root filesystem, with no extra capabilities and no host networking.
Home Assistant gets 260 seconds to shut down, which covers the 240 seconds the image allows it.

## Values

| Value | Default |
| --- | --- |
| `image.repository` | `ghcr.io/home-assistant/home-assistant` |
| `image.tag` | empty, which uses the chart's `appVersion` |
| `database.existingSecret` | empty, which keeps SQLite in `/config` |
| `database.secretKey` | `uri`, the key holding a `postgresql://` URL |
| `extraConfig` | empty string, added to the end of `configuration.yaml` verbatim |
| `metrics.enabled` | `false`; when `true`, also creates a `ServiceMonitor` scraping `/api/prometheus` |
| `persistence.size` | `5Gi` |
| `persistence.storageClass` | empty, which uses the cluster's default |
| `backups.volume` | `{}`; any Kubernetes volume source, mounted at `/config/backups`; empty keeps backups in the `/config` volume |
| `podAnnotations` | `{}` |
| `nodeSelector` | `{}` |
| `resources` | `{}` |
| `httpRoute.enabled` | `false`; when `true`, creates a Gateway API `HTTPRoute` to the Service |
| `httpRoute.parentRefs` | `[]` |
| `httpRoute.hostnames` | `[]` |

## Fixed settings

- `configuration.yaml` is written by the chart and copied over `/config/configuration.yaml` on every start, so changes to it belong in `extraConfig`.
  It is copied rather than mounted because a Home Assistant restore deletes everything in `/config` except `backups`, and fails on a mounted file.
  Automations, scripts and scenes made in the UI are kept: their files are only created when missing.
- `HA_DISABLE_LOG_FILE` is `true`, so Home Assistant logs to stdout only and doesn't also write an ever-growing log in `/config`.
- With `metrics.enabled`, `prometheus` is set with `requires_auth: false`, so the metrics endpoint needs no login.
  The alternative is a token that can only be made by hand in the UI.
- With `database.existingSecret`, `recorder` reads its URL from the `RECORDER_DB_URL` environment variable.
- There is no `http:` block, because Home Assistant has deprecated it in YAML and reverts it unless it is confirmed in the UI.

## Requirements

- A storage class that can provide a ReadWriteOnce volume, or `persistence.storageClass` naming one.
  SQLite needs block storage for `/config`, not NFS.
- For PostgreSQL, a Secret in the release's namespace with the database URL under `database.secretKey`.
- For `metrics.enabled`, the Prometheus Operator's `ServiceMonitor` CRD.
- For `httpRoute.enabled`, the Gateway API's `HTTPRoute` CRD.

## Usage

```sh
helm repo add home-assistant https://tonylea.github.io/helm-chart-home-assistant
helm install home-assistant home-assistant/home-assistant --values my-values.yaml
```

An example `my-values.yaml`:

```yaml
database:
  existingSecret: home-assistant-db
persistence:
  size: 10Gi
backups:
  volume:
    nfs:
      server: nas.example.com
      path: /exports/home-assistant-backups
metrics:
  enabled: true
httpRoute:
  enabled: true
  parentRefs:
    - name: gateway
      namespace: gateway-system
  hostnames:
    - home-assistant.example.com
extraConfig: |
  logger:
    default: !secret log_level
```

### First setup behind a reverse proxy

Home Assistant refuses requests that come through a reverse proxy until the proxy is trusted.
Do the first setup through `kubectl port-forward`:

```sh
kubectl port-forward service/home-assistant 8123:8123
```

Then set the trusted proxies under Settings > System > Network, and confirm the change when asked.
An unconfirmed change is undone after 5 minutes.

### Network interfaces

If the pod has more than one network interface, choose which ones discovery uses on the same Settings > System > Network page.

## Development

Pull requests run:

- `helm lint --strict`, and the rendered chart checked by kubeconform against Kubernetes 1.37.
- helm-unittest's tests in `tests/`.
- An install with chart-testing in a kind cluster, using the chart's default values.

Commits follow Conventional Commits.
Releases are versioned and tagged automatically from `main`, and published to the Helm repository on this repo's GitHub Pages.
