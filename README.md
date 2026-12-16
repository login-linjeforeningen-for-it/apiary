<div align="center">

<img src="https://s3.login.no/beehive/img/logo/logo-white-small.svg" alt="Login logo" width="80" height="80" />

<h1>Apiary</h1>

<p>
  <img src="https://img.shields.io/badge/Kubernetes-fd8738?style=flat-square&logo=kubernetes&logoColor=white" alt="Kubernetes" />
  <img src="https://img.shields.io/badge/k3s-fd8738?style=flat-square&logo=k3s&logoColor=white" alt="k3s" />
  <img src="https://img.shields.io/badge/Argo_CD-fd8738?style=flat-square&logo=argo&logoColor=white" alt="Argo CD" />
  <img src="https://img.shields.io/badge/Traefik-fd8738?style=flat-square&logo=traefikproxy&logoColor=white" alt="Traefik" />
</p>

</div>

---

Kubernetes cluster for Login. Argo CD watches this repository and applies whatever is on main.

The cluster runs k3s on a single NixOS node, declared in the `nixos` repository as `hosts/apiary-1`.

## Adding a Service

1. Add a folder under `services/`. The folder name becomes the Argo CD application and the namespace.
2. Add manifests and a `kustomization.yaml` that includes `../../base/networkpolicy`.
3. Push to main.

Argo CD picks it up within three minutes. Deleting the folder removes the service.

Secrets come from 1Password through an `ExternalSecret` against the `1password` ClusterSecretStore. Databases use CloudNativePG with backups to OVH Object Storage. Service namespaces enforce the `restricted` pod security standard.

## Exposing a Service

Add an `Ingress` with one of the two classes. external-dns creates the DNS record and Traefik serves it with the `*.login.no` wildcard certificate, so no `secretName` is needed.

| Class      | Reachable from | Record points at |
|------------|----------------|------------------|
| `public`   | anywhere       | `128.39.142.138` |
| `internal` | HIX-Lab only   | `128.39.140.144` |

Neither class is the default. An `Ingress` without `ingressClassName` is not exposed.

## Cluster Access

The node is not routable from outside the network. Tunnel through the jump host:

```bash
ssh -f -N -L 6443:10.30.0.30:6443 onprem
export KUBECONFIG=$PWD/kubeconfig.tunnel
kubectl get nodes
```

Argo CD is at [argocd.login.no](https://argocd.login.no) and SigNoz at [signoz.login.no](https://signoz.login.no), both behind Authentik. If Authentik is down:

```bash
kubectl -n argocd port-forward svc/argocd-server 8080:443
```

## Project Structure

- `bootstrap/root.yaml` - Root application, applied by hand once per cluster
- `apps/charts/` - One application per Helm chart
- `apps/sets/` - ApplicationSets that generate the `infra/` and `services/` applications
- `infra/` - Cluster config for each chart, one folder per namespace, deployed as `<namespace>-config`
- `services/` - One folder per service
- `base/networkpolicy/` - Default ingress policy shared by all services
