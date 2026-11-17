# Jellyfin media server

This repository contains the manifests for the media stack running on my k3s
homelab. It started as a small Jellyfin deployment and grew to include the usual
automation tools around it.

The stack runs in the `media` namespace and consists of:

- Jellyfin for serving the library
- Seerr for media requests
- Sonarr and Radarr for library management
- Bazarr for subtitle automation
- Prowlarr for indexer management, with FlareSolverr to get past Cloudflare
  challenges on protected indexers
- qBittorrent for downloads, with its traffic routed through a Proton WireGuard
  connection

This is how all these applications work together:

![Application flow](docs/media-application-flow.drawio.svg)

And this is how the stack is deployed in Kubernetes (props to Kubediagrams for automatically generating this):

![Kubernetes resources in the media namespace](docs/media-architecture.svg)

## Screenshots

<table>
  <tr>
    <td width="50%" align="center">
      <a href="docs/screenshots/jellyfin-ui.png"><img src="docs/screenshots/jellyfin-ui.png" alt="Jellyfin library" width="100%"></a>
      <br><sub><b>Jellyfin</b></sub>
    </td>
    <td width="50%" align="center">
      <a href="docs/screenshots/seerr-ui.png"><img src="docs/screenshots/seerr-ui.png" alt="Seerr request management" width="100%"></a>
      <br><sub><b>Seerr</b></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="docs/screenshots/sonarr-ui.png"><img src="docs/screenshots/sonarr-ui.png" alt="Sonarr series library" width="100%"></a>
      <br><sub><b>Sonarr</b></sub>
    </td>
    <td width="50%" align="center">
      <a href="docs/screenshots/radarr-ui.png"><img src="docs/screenshots/radarr-ui.png" alt="Radarr movie library" width="100%"></a>
      <br><sub><b>Radarr</b></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="docs/screenshots/prowlarr-indexers.png"><img src="docs/screenshots/prowlarr-indexers.png" alt="Prowlarr indexers" width="100%"></a>
      <br><sub><b>Prowlarr</b></sub>
    </td>
    <td width="50%" align="center">
      <a href="docs/screenshots/qbittorrent-ui.png"><img src="docs/screenshots/qbittorrent-ui.png" alt="qBittorrent transfers" width="100%"></a>
      <br><sub><b>qBittorrent</b></sub>
    </td>
  </tr>
</table>

## How it works

Jellyfin and Seerr use `LoadBalancer` Services. We don't support autoscaling, but using the ServiceLB included in k3s is convenient because it uses the expected ports instead of NodePorts in the Kubernetes range.

The administration interfaces for Sonarr, Radarr, Bazarr, Prowlarr, and qBittorrent
remain inside the cluster and can be reached locally with `port-forward.sh`.
The script is just a wrapper around `kubectl port-forward` calls for each app.

| Application | Port | Service type |
| --- | ---: | --- |
| Jellyfin | 8096/TCP, 7359/UDP | LoadBalancer |
| Seerr | 5055/TCP | LoadBalancer |
| Sonarr | 8989/TCP | ClusterIP |
| Radarr | 7878/TCP | ClusterIP |
| Bazarr | 6767/TCP | ClusterIP |
| Prowlarr | 9696/TCP | ClusterIP |
| FlareSolverr | 8191/TCP | ClusterIP |
| qBittorrent | 8080/TCP | ClusterIP |

## Storage

This setup uses static local PersistentVolumes rather than a dynamic storage
provisioner. Every PV is tied to the node named `walnut` and uses a path below
`/home/felipe/jellyfin`.

There is one 100 Gi volume shared by Sonarr, Radarr, Bazarr, qBittorrent, and Jellyfin.
Each application also has its own configuration volume. The reclaim policy is
`Retain`, so deleting a claim does not remove the files from disk.

Bazarr writes downloaded subtitle files alongside the corresponding movies and
episodes below `/data/media`, allowing Jellyfin to discover them during library
scans. Its settings, database, logs, and backups remain in its separate `/config`
volume. Configure its Sonarr and Radarr connections using the cluster-local URLs
`http://sonarr:8989` and `http://radarr:7878`, respectively; all three applications
see identical media paths below `/data`.

Jellyfin also needs a cache to write transcoding segments and other temporary files.
It is mounted as an emptyDir ephemeral volume, so it follows the Pod lifecycle (eg. we don't keep stale caches when rolling out a Deployment update).

Before applying the manifests, create the directories used by the volumes:

```bash
mkdir -p data/media
mkdir -p app-config/{bazarr,jellyfin,prowlarr,qbittorrent,radarr,seerr,sonarr}
```

If this is being deployed somewhere else, update the hostname and local paths
in `kubernetes/storage/` first. Local volumes also mean that these workloads
cannot move to another node unless the storage is moved with them.

## Deploying

The cluster needs to have a working `LoadBalancer` implementation. k3s includes
ServiceLB by default unless it has been disabled.

Apply the namespace and storage before the workloads:

```bash
kubectl apply -f kubernetes/namespace.yaml
kubectl apply -f kubernetes/storage/

for app in bazarr flaresolverr jellyfin prowlarr qbittorrent radarr seerr sonarr; do
  kubectl apply -f "kubernetes/$app/"
done
```

Check that everything came up:

```bash
kubectl get deployments,services,pvc -n media
kubectl get pv
```

To open the internal dashboards on localhost:

```bash
./port-forward.sh
```

FlareSolverr has no UI and keeps no state, so it has no volume and is not in
`port-forward.sh`. To use it for Cloudflare-protected indexers, go to Settings >
Indexers in Prowlarr, add a FlareSolverr proxy with host `http://flaresolverr:8191`
and a tag (e.g. `flaresolverr`), then add the same tag to each indexer that needs it.

The qBittorrent container expects its WireGuard configuration in its persistent
`/config` volume. VPN credentials and generated application configuration are
local runtime data and are ignored by Git.

I use the `hotio` image for qBittorrent because it has WireGuard bundled.
It creates a network adapter named `wg0` for the qBittorrent Pod, and we can configure QBittorrent to exclusively bind to this adapter.
If the VPN goes down for some reason (eg. Proton server becomes unavailable), QBittorrent cannot send or receive any data in the P2P network, so we are always protected.
