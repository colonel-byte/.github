# Colonel Byte

Tooling for standing up and running Kubernetes in air-gapped environments.

## Cargoship

**[cargoship](https://github.com/colonel-byte/cargoship)** is a Go CLI that builds a self-contained, offline Kubernetes distro package (K3s, RKE2, or upstream Kubernetes), publishes it to an OCI registry, and then bootstraps, upgrades, and manages the cluster on target hosts over SSH.

| Repo                                                                                         | What it is                                                                  |
| -------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| [cargoship](https://github.com/colonel-byte/cargoship)                                       | The CLI: package creation and cluster lifecycle management                  |
| [cargoship-rancher-rke2](https://github.com/colonel-byte/cargoship-rancher-rke2)             | Hardened cargoship package definitions for Rancher RKE2                     |
| [terraform-provider-cargoship](https://github.com/colonel-byte/terraform-provider-cargoship) | OpenTofu provider: the same phases as `cargoship apply`, driven from `tofu` |
| [setup-cargoship](https://github.com/colonel-byte/setup-cargoship)                           | GitHub Action that installs `cargoship` in a workflow                       |

## Cluster API

Providers for running [Cluster API](https://cluster-api.sigs.k8s.io/) on disconnected networks.

| Repo                                                                                                 | What it is                                                                                     |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| [cluster-api-provider-cargoship](https://github.com/colonel-byte/cluster-api-provider-cargoship)     | Bootstrap and control-plane provider that stands up clusters with cargoship instead of kubeadm |
| [cluster-api-addon-provider-zarf](https://github.com/colonel-byte/cluster-api-addon-provider-zarf)   | Add-on provider that deploys Zarf packages onto workload clusters (early development)          |
| [cluster-api-ipam-provider-netbox](https://github.com/colonel-byte/cluster-api-ipam-provider-netbox) | IPAM provider that allocates addresses from NetBox                                             |

## Zarf packages

[Zarf](https://github.com/zarf-dev/zarf) packages published to `oci://ghcr.io/colonel-byte/zarf/` and signed with the org [cosign key](https://github.com/colonel-byte/.github/blob/main/cosign.pub).

| Repo                                                                                     | What it carries                                            |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| [zarf-init-slim](https://github.com/colonel-byte/zarf-init-slim)                         | The upstream Zarf init components, without `k3s`           |
| [zarf-operator-capi](https://github.com/colonel-byte/zarf-operator-capi)                 | Cluster API Operator and the core Cluster API provider     |
| [zarf-capi-provider-incus](https://github.com/colonel-byte/zarf-capi-provider-incus)     | Incus infrastructure provider for Cluster API              |
| [zarf-operator-cert-manager](https://github.com/colonel-byte/zarf-operator-cert-manager) | cert-manager                                               |
| [zarf-pkg-fluxcd](https://github.com/colonel-byte/zarf-pkg-fluxcd)                       | Flux CD                                                    |
| [zarf-pkg-rancher](https://github.com/colonel-byte/zarf-pkg-rancher)                     | Rancher, its auth providers, and the images it pulls later |
| [zarf-app-external-dns](https://github.com/colonel-byte/zarf-app-external-dns)           | ExternalDNS                                                |
| [zarf-csi-aws](https://github.com/colonel-byte/zarf-csi-aws)                             | AWS CSI storage drivers                                    |
| [zarf-csi-local-path](https://github.com/colonel-byte/zarf-csi-local-path)               | Local path provisioner                                     |
| [zarf-csi-rook-ceph](https://github.com/colonel-byte/zarf-csi-rook-ceph)                 | Rook Ceph                                                  |
| [zarf-binary-packer](https://github.com/colonel-byte/zarf-binary-packer)                 | HashiCorp Packer and plugins (no cluster needed)           |
