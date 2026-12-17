<a id="bill-of-materials-and-release-lock"></a>

# Bill of materials

[Overview](README.md) · [All steps](README.md#prepare-the-environment) · [References](README.md#references) · [Test results →](reference-run.md)

[Hardware](#hardware-and-virtual-machines) · [Kubernetes](#kubernetes-and-networking) · [BlueField-3](#bluefield-3-and-sztp) · [F5](#f5-big-ip-next-for-kubernetes) · [Access](#licensing-and-access)

Plan capacity and access before [step 1](start-here.md). Versions below match the [reference deployment](reference-run.md#what-the-lab-established) unless marked as examples. Test substitutions separately.

<a id="reference-stack-and-new-candidate"></a>
<a id="reference-stack-and-site-checks"></a>
<a id="host-and-virtual-machines--steps-12"></a>

## Hardware and virtual machines

| Component | Reference configuration |
| --- | --- |
| Host | x86-64 server with KVM, libvirt, DOCA host drivers and RShim. The tested host ran Ubuntu Server 22.04.5. The host examples use 24.04 with monolithic libvirtd. |
| DPU | NVIDIA BlueField-3 on PCIe (lab inventory B3220), active NIC firmware `32.49.1014`. [Check your card’s SKU, PSID and firmware](baseline.md#21-identify-and-inventory-the-host--base-01). |
| Control plane (`cp1`) | Ubuntu 24.04.5 amd64, 4 vCPUs, 8 GiB RAM, 80 GiB disk |
| Worker (`worker1`) | Ubuntu 24.04.5 amd64, 16 vCPUs, 32 GiB RAM, 200 GiB disk |
| External HTTP client (`tgen`) | Linux with the [test tools listed in step 1](start-here.md#12-confirm-inputs-with-their-owners) |

Choose the VM profile for the guest image, even when the host runs a different Ubuntu release. Allow additional capacity for the host, images, NFS storage and backups.

<a id="kubernetes-and-networking--steps-3-and-6"></a>

## Kubernetes and networking

The Container Storage Interface (CSI) driver provides Kubernetes volumes on the Network File System (NFS) share.

| Component | Reference version |
| --- | --- |
| Kubernetes | 1.35.9, Debian package `1.35.9-1.1` · [APT key and installation](baseline-cluster.md#315-install-kubernetes-135-packages) |
| containerd | 2.2.1 |
| Pod and secondary networks | Calico 3.32.2, Multus 4.3.1, SR-IOV device plugin 3.11.0 |
| Helm and Gateway API | Helm 4.2.4, Gateway API 1.4.1 experimental CRDs |
| Storage and certificates | NFS CSI driver 4.13.4, cert-manager v1.21.2 |

<a id="bluefield-and-provisioning--steps-46"></a>
<a id="delivery-contract"></a>
<a id="sztp-client"></a>
<a id="build-client"></a>
<a id="xverse"></a>
<a id="stable-package-and-per-run-inputs"></a>

## BlueField-3 and sZTP

| Component | Reference version or setting |
| --- | --- |
| BlueField boot bundle (BFB) | `bf-bundle-3.5.0-89_26.07_ubuntu-24.04_64k_prod.bfb` |
| BFB SHA-256 | `823958b7fcf9f9354a640a88f0e3b06807204209fa9201c46b6e285202aee243` |
| BF3 OS and kernel | Ubuntu 24.04.4 after installation, 24.04.5 after updates. Kernel `6.8.0-1030-bluefield-64k`. |
| DOCA and Open vSwitch (OVS) | DOCA build `3.5.0098`, OVS `3.5.0052`. Use `DOCA_RELEASE=3.5.0` in Xverse. Confirm vendor support separately. |
| F5 resources | 2,048 hugepages of 2 MiB each (4 GiB) and two Scalable Functions (SF1 on each port) |
| sZTP client | Linux ARM64, [tested Git revision](reference-run.md#what-the-lab-established) and [matching systemd unit](https://github.com/fl-sztp/sztp-client/blob/0b3fe5e74b02a9067937d06b727fa4b6c03192ac/packaging/systemd/sztp-client.service). Obtain the [complete delivery](start-here.md#client-delivery) before installing the BFB. |
| Xverse | **BIG-IP Next for Kubernetes (DPU)** service with [pre and post scripts](onboarding.md#51-confirm-the-device-and-service--xverse-01) at version 1.0.0, progress schema 2 and handoff schema 1.1 |

<a id="cluster-dependencies-and-f5--steps-67"></a>

## F5 BIG-IP Next for Kubernetes

| Component | Reference version |
| --- | --- |
| BIG-IP Next images and cert-gen | 2.4.0 and 0.9.3 |
| F5 Lifecycle Operator (FLO) | `v2.30.0-0.5.2` with the [changes in step 7](f5-deployment.md#72-install-the-f5-operator-and-create-the-instance--cluster-04) |
| Traffic Management Microkernel (TMM) | `v10.204.15-0.1.46` |
| TMM image digest | `sha256:8ab355cc56422c0b31ac445cfaa9e211094a4d20e8dd53fee958657d3ceff54c` |

<a id="acquisition-checklist"></a>
<a id="when-to-fill-each-part-of-the-lock"></a>
<a id="terms-used-in-the-guide"></a>

## Licensing and access

- **NVIDIA** — Obtain the [BFB and DOCA packages](https://developer.nvidia.com/doca-archive) from an authorized source. Match the filename and full SHA-256 to the approved image before installation.
- **FusionLayer** — Arrange [client delivery and Xverse access](contributors.md#licensing) and an authorized operator for device registration and activation.
- **F5** — Confirm MyF5 access, permission to pull from the F5 Artifact Registry (FAR) at `repo.f5.com` and a license with sufficient capacity for the entire test window. Verify chart hashes and image digests against the approved delivery.

---

[↑ Top](#bill-of-materials) · [Overview](README.md) · [All steps](README.md#prepare-the-environment) · [References](README.md#references) · [Test results →](reference-run.md)
