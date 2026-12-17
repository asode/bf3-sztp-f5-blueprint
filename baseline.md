<a id="2-build-the-host-and-vms"></a>

# 2. Configure the host and build the VMs

**Step 2 of 9** · [Overview](README.md) · [All steps](README.md#prepare-the-environment) · [References](README.md#references) · [← Previous](start-here.md) · [Next →](baseline-cluster.md)

Connect the control plane and worker VMs to the BF3 management network. Configure the host to route traffic and serve separate NFS shares for onboarding and F5.

<a id="prerequisites"></a>

## Before you begin

- Complete [step 1](start-here.md#verify).
- Confirm the [Linux host requirements](README.md#requirements) and authorization for the host, BF3, disks, networks and test window.

<a id="procedure"></a>

## In this step

| Start here | Where you work | What you finish |
| --- | --- | --- |
| [2.1 · Inventory](#21-identify-and-inventory-the-host--base-01) | Host | Identify the card and account for existing resources. |
| [2.2 · Package](#22-review-the-files-and-transfer-the-package) | Workstation → host | Adapt the files, build the archive, transfer it and verify the hashes. |
| [2.3 · Host network](#23-set-up-the-host-network-and-storage--base-02) | Host | Check the management network, disk pool and route to BF3. |
| [2.4 · VMs](#24-create-or-reuse-the-two-vms) | Host → guests → host | Match each domain to its disk and interfaces. |
| [2.5 · Guest network](#25-configure-guest-networking) | Workstation → each VM | Test NIC2 while keeping management access on NIC1. |
| [2.6 · Startup and NFS](#26-configure-host-startup-and-nfs-exports) | Host | Verify the guard and both export policies. |

[Verify](#verify)

---

<a id="base-01-allocate-and-inventory"></a>

<a id="1-identify-and-inventory-the-host--base-01"></a>

<a id="21-identify-and-inventory-the-host--base-01"></a>

### 2.1. Identify and inventory the host

**Run on** — Host console or verified SSH · sudo operator · Bash in any directory until the package arrives

Follow the [terminal checks](start-here.md#14-check-every-new-terminal-or-phase). No package is needed yet. Keep the output private. Record the host, card and resource inventory with your run records on the workstation.

> [!WARNING]
> **Stop** if the card serial, PCI address, PSID or owner is uncertain.

- Check whether DPF, a DPU operator, a host agent, the management controller (BMC) or another RShim instance controls the card.
- If another manager can provision it, agree on a handover and restoration plan. Confirm exclusive control before taking over. Leave cluster-wide controllers in place.

<a id="fresh-host-preparation"></a>

<a id="check-the-linux-host"></a>

#### 2.1.1 Check the Linux host

**Run on** — Host · operator · sudo for package installation

Compare the host OS and capacity with the [BOM](bom.md#hardware-and-virtual-machines). Check the management address and gateway. Reserve the BF3 slot, management connection and test ports.

Allow **20 vCPUs, 40 GiB RAM and 280 GiB of virtual disk** for the pair, plus space for the host, images, NFS and backups.

> [!WARNING]
> Keep the host system disk, BF3 storage and unrelated volumes out of the VM allocation.

**Only if inventory tools are missing** — Review the package changes before installing them.

```bash
# Install the tools needed to identify the card and its network drivers.
sudo apt-get update
sudo apt-get install --no-remove pciutils kmod iproute2 ethtool
```

**Run on** — Linux host · operator

Check KVM, time and DNS on every run. Substitute your approved Ubuntu mirror if needed.

```bash
# Check for the KVM device, a working clock and mirror DNS before VM setup.
test -c /dev/kvm
timedatectl status
getent ahostsv4 archive.ubuntu.com
```

**Expected result** — The KVM device exists, the clock is synchronized and the mirror name resolves. Stop on failure. Confirm repository access when updating the package list in [2.3.1](#231-install-the-host-prerequisites).

Continue to 2.1.2. Its inventory shows whether host drivers and RShim are installed. Return to the block below only if they are missing.

<details>
<summary>Only if needed · Install compatible host drivers and RShim</summary>

Confirm the host OS, kernel, Secure Boot policy and card firmware with the owner. Select the approved **host** release from the [NVIDIA DOCA archive](https://developer.nvidia.com/doca-archive). Check host compatibility separately from the DOCA version in the BF3 image.

Follow the release instructions for the signed packages, driver profile, headers, RShim and BFB utilities. Record the repository, revisions and installation commands.

Check module signing and agree on any pending firmware activation with the card owner. Schedule any required host reboot separately. Repeat the inventory on the resulting kernel.

</details>

<a id="host-inventory"></a>

#### 2.1.2 Identify the running drivers, networks and disks

**Run on** — Host · sudo operator · same Bash session

Record the running kernel, installed and loaded drivers, RShim and card identity. Resolve missing evidence with the owner before changing the host.

**Inventory only · run one line at a time.** Record each exit code before moving on. Keep missing tools separate from access errors.

```bash
# Confirm the host, user and kernel before inspecting hardware.
hostname
id -un
cat /etc/os-release
uname -r
# Identify PCI devices and check installed drivers against loaded modules.
lspci -Dnn
dkms status
dpkg-query -W 'linux-image*' 'mlnx*' 'doca*' 'rshim*'
lsmod
modinfo mlx5_core
# Check the RShim service used to reach the card from the host.
systemctl status rshim --no-pager
```

Compare the loaded `mlx5_core` with the installed module. `modinfo` describes the file on disk.

**Match the card to RShim** — [Check sudo access](start-here.md#sudo-access). Substitute the allocated interface for `rshim0` and match its PCI slot to the card’s network functions.

```bash
# Read the card serial, PSID and firmware, then match the RShim PCI device.
sudo devlink dev info
sudo grep -E 'DEV_NAME|BOOT_MODE|DEV_INFO' /dev/rshim0/misc
```

In the workstation's `private/run.env`, set `BP_SERIAL` to the `serial_number` value and `BP_PSID` to the `fw.psid` value from the `devlink` output. Record running and stored firmware separately. Confirm any missing fields with the owner using the BMC or current BF3 OS. Stop if the mapping is unclear. Recheck it and verify BF3 console access before installing the BFB.

**Network, NFS and disks** — Run one line at a time. Record missing tools and repeat those queries after [installing the prerequisites](#231-install-the-host-prerequisites). Stop on access errors or unclear ownership.

```bash
# Record existing firewall rules before adding a routed network.
sudo nft list ruleset
sudo iptables-save
# Look for existing networks, guests and storage pools to avoid conflicts.
sudo systemctl status libvirtd --no-pager
sudo virsh --connect qemu:///system net-list --all
sudo virsh --connect qemu:///system list --all
sudo virsh --connect qemu:///system pool-list --all
# Check current NFS clients and routes before allocating addresses.
sudo exportfs -v
ip -brief address
ip -4 route
# Check mounts and free space before allocating VM disks.
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
df -h
```

**Network and storage pool · run one line at a time.** Replace `default` with each allocated name where needed. Check settings and existing volumes before reserving addresses or disks.

```bash
# Check the default network's bridge and subnet before reuse.
sudo virsh --connect qemu:///system net-info default
sudo virsh --connect qemu:///system net-dumpxml default
# Locate the storage pool and identify disks already in use.
sudo virsh --connect qemu:///system pool-info default
sudo virsh --connect qemu:///system pool-dumpxml default
sudo virsh --connect qemu:///system vol-list default
```

Record pool paths, mounts, free space, volumes, network ranges and owners. For a clean run, use fresh disks, network and export paths. Isolate previous deployments with their owner before allocating addresses. Back up their definitions, check for active clients and agree how to restore them. Leave unrelated resources untouched.
Resolve access errors. For missing networks or pools record the failed
lookup and approved creation plan. Revisit assumptions after deferred reads.

**Stop** if a firewall rule, export or allocation is unexplained. This example requires a dedicated NFS service. Before reassigning an IP, check what the old exports would allow. Resolve stale permissions with the owner **before starting a VM with that address**.

**Expected result** — The device and its owner are identified. All existing networks, disks, shares and any deferred checks are recorded for review.

---

<a id="review-the-files-and-transfer-the-package"></a>

<a id="2-review-the-files-and-transfer-the-package"></a>

### 2.2. Review the files and transfer the package

<a id="221-adapt-and-send-the-package"></a>

#### 2.2.1 Adapt the files


**Run on** — Workstation · tester · working copy

1. Confirm the networks, storage pool, addresses and paths with their owners. For new VMs reserve four unique MAC addresses. For existing VMs use the original inventory.
2. Obtain a stable BF3 address before granting firewall or NFS access. In step 4, match the [DHCP reservation](baseline-bf3.md#421-confirm-the-oob-address) to the installed card.
3. Complete the shared values in `private/run.env`. Use the [file map](#reference-b--files-that-must-change-together) below to adapt each configuration and matching non-secret command example. Review unchanged examples and [all five files that use the BF3 address](#important-example-changing-the-bf3-address). Keep credentials and generated inputs private.

<a id="change-every-dependent-file-together"></a>
<a id="reference-b--files-that-must-change-together"></a>

**Files that must change together**

After step 2.1, verify the original `SHA256SUMS` and work on a private copy.
Review the allocation with the network owner. Adapt the mapped files and
command examples without changing [node names](start-here.md#required-kubernetes-node-names).
[Package the reviewed copy](#prepare-and-transfer-a-reviewed-package) before step 2.3. Preserve the original.

Use the table again as later inputs become available. Keep the following files out of the shared archive.

- Fill in each VM's private Netplan copy during step 2.5, once its interface names and MAC addresses are known.
- Keep the Xverse pre-configuration and its export private. Follow [step 5.3](onboarding.md#53-save-and-verify-the-device-settings--xverse-02) to supply the join token securely.
- Create the private SF inputs on `cp1` only after the handoff.

Paths are relative to the package root.

| Setting being changed | Files and checks that depend on it |
|---|---|
| Host uplink / routed bridge / node subnet. The uplink is the host interface that carries `BP_API_GATEWAY` | `artifacts/baseline/opi-bnk-node.xml`, `node-guard.nft` and `opi-bnk-node-network.service` in the same directory |
| VM setup | [Cloud seed and virtual NICs](#242-cloud-image-with-cloud-init), [VM console](#open-vm-console), both domain names and disk paths |
| VM management subnet / bridge | `artifacts/baseline/management-network.xml`, host allocation and both VMs' NIC1 addresses. Check for overlap with node, pod, service and external networks. |
| cp1/worker1 interfaces, MACs and node IPs | Plan addresses in `artifacts/baseline/cp1-netplan.yaml.example`, `worker1-netplan.yaml.example`, guard, both exports, `kubeadm-init.yaml` and worker1 kubelet node-IP in step 3. Fill actual interface names/MACs in private Netplan copies in step 2.5. |
| BF3 management IPv4 | Update the [five dependent files](#important-example-changing-the-bf3-address) together. |
| API endpoint / node subnet / gateway | `artifacts/baseline/kubeadm-init.yaml`, private pre settings `K8S_API_SERVER_ENDPOINT`, `DPU_MGMT_ROUTE_DESTINATION_CIDR`, `DPU_MGMT_ROUTE_GATEWAY_IP` |
| Pod and Service CIDRs | `kubeadm-init.yaml`, `artifacts/f5/observed/network/calico-v3.32.2/installation.yaml` and all selected network-resource definitions |
| Handoff NFS path/clients | `artifacts/baseline/opi-bnk-handoff.exports`, private pre `HANDOFF_NFS_MOUNT_SOURCE`, cp1 mount and handoff path |
| CSI NFS path/clients | `artifacts/baseline/opi-bnk.exports`, `artifacts/f5/observed/network/nfs-csi-v4.13.4/storageclass.yaml` |
| SF resource/BDF selectors | After the handoff, create the [cp1 input copies](cluster-deployment.md#lock-the-sf-inputs-from-this-handoff) of `sf-cm.json` and `network-attachments.yaml`. Record their separate manifest and match resource names to the F5 profile. Preserve the first adapted archive. |
| `BP_SELF_IP`, `BP_VIP` | In `artifacts/f5/inputs/bnk-gateway/infra-external.draft.yaml` set **both ends** of the single-address pools `external-self` and `external-vip` respectively. Follow `ipamRefs` in that file and `gatewaysettings.draft.yaml`. Check Gateway status, ARP and HTTP against this pair. |
| `BP_EXTERNAL_PREFIX`, `BP_TEST_INTERFACE` | Verify the external subnet and actual tgen address/prefix and link. The prefix is inventory for this check, not an extra field in the IP pools. |
| Gateway/pool/namespace names | All `artifacts/f5/inputs/bnk-gateway/` manifests, the Service/Deployment under `inputs/bnk-agnhost/`, and validation selectors |
| Cluster CA public key hash | Set `BP_CA_HASH` on cp1 and copy the full `sha256:…` value to `K8S_CA_HASH` in Xverse. Compare it with the selected cluster and handoff. |
| BF3 join token | Check [assessment recipients](onboarding.md#create-the-join-token) first. Use the protected cp1 file, Xverse `K8S_JOIN_TOKEN` field and protected exports. A new token changes the delivered pre hash. Keep the token out of `run.env`, shared files and logs. |

The relative `observed/` and `inputs/` paths in the table share the `artifacts/f5/` prefix. Update the matching non-secret examples in the command pages before hashing the adapted package. Keep credentials and later private inputs outside those pages. Do not perform a blind global replacement.

**Before signing off the copy**, compare these example values with your
allocation in the files above and in the commands you will paste.

| Example | Check these uses together |
| --- | --- |
| `10.203.0.0/24` and `10.203.0.1` | Routed bridge in `opi-bnk-node.xml`, guest next hops, NFS exports and mounts, CSI `storageclass.yaml` server, BF3 route and both Xverse route/NFS inputs. The OOB next hop is `BP_API_GATEWAY`, not the bridge. |
| `10.203.0.10` and `10.203.0.11` | VM Netplan, kubeadm, worker join, export clients and firewall rules. Compare API address with `BP_API_IP`. |
| `172.22.222.3` | Replace in the five BF3-dependent files below. Do not copy a previous handoff. |
| `172.16.3.2`, `172.16.3.3` and `ens1f1np1` | External pools, VLAN, network owner’s allocation, tgen interface and client checks. |

Inspect the examples in `start-here.md`, `baseline-cluster.md`, `baseline-bf3.md`
and `onboarding.md` as well as this page. Stop on any unexplained old address.

<a id="important-example-changing-the-bf3-address"></a>

**Example · change the BF3 management address**

Set `BP_BF3_IP` in each applicable `private/run.env`. For example, when replacing `172.22.222.3` with your reserved address, also update **five files under `artifacts/baseline/`**.

- `cp1-netplan.yaml.example` and `worker1-netplan.yaml.example` (both guest routes)
- `opi-bnk.exports` and `opi-bnk-handoff.exports` (authorized clients)
- `node-guard.nft` (both forwarding directions and the NFS input allowlist)

Do not change the host gateway or NFS server address to the BF3 address.

After onboarding, independently check the discovered IP, kubelet argument, handoff IP and Kubernetes `InternalIP`. If the address changes but any dependency remains stale, stop the run before acceptance.

<a id="prepare-and-transfer-a-reviewed-package"></a>

#### 2.2.2 Build the archive

**Run on** — Workstation · tester · working copy after step 2.1 and before step 2.3

Use the workstation’s `BP_RUN`. Adapt only [mapped files](#reference-b--files-that-must-change-together) and matching non-secret examples after inventory. Resolve `PENDING` and `<...>` values before their phase.

Check edited files for credentials before packing. Keep exports outside the package and private files under `private/`. The archive contains both manifests and the files listed in `SHA256SUMS`. Recipients use `ADAPTED.SHA256SUMS` to check the edited copies.

```bash
# Load the run ID for the archive name and keep new files private.
set -euo pipefail
umask 077
source ./private/run.env
# Use the original file list to exclude private inputs from the archive.
awk '{print $2}' SHA256SUMS > private/package-files.txt
test ! -e ADAPTED.SHA256SUMS
# Recalculate each checksum so recipients can verify the site-specific files.
while IFS= read -r package_file
do
  test -f "$package_file"
  sha256sum "$package_file"
done < private/package-files.txt > ADAPTED.SHA256SUMS
sha256sum -c ADAPTED.SHA256SUMS
# Bundle the listed files and both manifests for transfer.
BP_ARCHIVE="private/blueprint-$BP_RUN.tar.gz"
test ! -e "$BP_ARCHIVE"
COPYFILE_DISABLE=1 tar -czf "$BP_ARCHIVE" -T private/package-files.txt SHA256SUMS ADAPTED.SHA256SUMS
# Keep all three hashes so the recipient can check the transfer.
sha256sum "$BP_ARCHIVE" SHA256SUMS ADAPTED.SHA256SUMS
```

**Expected result** — Adapted checksums pass. Save all three hashes. Review `tar -tzf "$BP_ARCHIVE"` and stop if it lists unexpected or private files.

- After changes, preserve earlier versions and rebuild in a fresh copy using the original `SHA256SUMS` file list.
- Keep private VM Netplan files and [cp1’s SF inputs](cluster-deployment.md#lock-the-sf-inputs-from-this-handoff) on their target machines with separate checksums.

<a id="send-the-archive-to-one-target"></a>

#### 2.2.3 Send the archive to one target

**Run on** — Workstation · tester · working copy

Send the same reviewed archive to each target, starting with the host. After reconnecting, repeat 1.4, return to the working copy and restore `BP_ARCHIVE` from the recorded path.

Set `BP_TARGET` to the destination’s verified alias. Repeat the destination check after reconnecting.

| Target | When |
| --- | --- |
| Host | After step 2.1, before step 2.3 |
| cp1 and worker1 | After guest SSH setup |
| BF3 | After BFB and SSH verification |
| tgen | Before the address checks in step 7.5 |

**Choose one transfer method.** Use the SSH and SCP commands below if you can connect directly. With an approved relay or an existing SSH terminal, verify the host and account at each hop. Create a fresh `blueprint-incoming` directory with mode `0700` in the destination home directory. Transfer only the archive as `package.tar.gz` with mode `0600`. Compare its SHA-256 at every hop, then continue at **Unpack and verify**. Never put credentials or private inputs in terminal history.

**Direct transfer · Check the destination before sending any files**

```bash
# Check the destination host and account before sending the package.
BP_TARGET=bp-host
ssh -n -o StrictHostKeyChecking=yes "$BP_TARGET" 'hostname
id -un'
```

**Stop** if the SSH check fails or the host or account differs from the allocation. Continue in the same workstation shell.

```bash
# Stop the transfer if any command fails.
set -euo pipefail
# Create a private staging directory without reusing an earlier upload.
ssh -n -o StrictHostKeyChecking=yes "$BP_TARGET" 'umask 077
test ! -e blueprint-incoming && mkdir blueprint-incoming'
# Copy the archive and print its remote checksum for comparison.
scp -o StrictHostKeyChecking=yes "$BP_ARCHIVE" "$BP_TARGET:blueprint-incoming/package.tar.gz"
ssh -n -o StrictHostKeyChecking=yes "$BP_TARGET" 'sha256sum blueprint-incoming/package.tar.gz'
```

Compare the remote archive hash with the recorded local hash. Stop on any mismatch. Open an interactive terminal on the same verified host.

**Unpack and verify on the destination**

**Run on** — Verified destination · allocated user · home directory

Use a fresh destination directory. Preserve files from earlier attempts.

```bash
# Unpack into a fresh directory to keep old files out of this run.
set -euo pipefail
umask 077
cd "$HOME"
test ! -e blueprint
mkdir blueprint
tar -xzf blueprint-incoming/package.tar.gz --no-same-owner --no-same-permissions -C blueprint
# Verify the adapted files before adding machine-specific inputs.
cd blueprint
sha256sum -c ADAPTED.SHA256SUMS
# Reserve an owner-only directory for those inputs.
mkdir private
chmod 700 private
```

**Expected result** — All adapted checksums pass. Keep `SHA256SUMS` as the original file list.

**Send the settings file**

**Run on** — Workstation · tester · working copy, same shell as the archive transfer

```bash
# Send the settings file and print both checksums for comparison.
scp -o StrictHostKeyChecking=yes private/run.env "$BP_TARGET:blueprint/private/run.env"
ssh -n -o StrictHostKeyChecking=yes "$BP_TARGET" 'chmod 600 blueprint/private/run.env
sha256sum blueprint/private/run.env'
sha256sum private/run.env
```

**Expected result** — Both checksums match. On the destination, [check the run ID](start-here.md#132-fill-in-the-file). If you use another directory, record it and update all paths together.

| Destination | Return to |
| --- | --- |
| Host | [2.2.4 · check the host copy](#224-check-the-host-copy) before step 2.3 |
| Each VM | [2.5 · identify NIC2](#252-identify-nic2-by-its-mac-address) |
| BF3 | [4.2.3 · On both VMs, check the routes to BF3](baseline-bf3.md#423-check-both-vm-routes) |
| `tgen` | [7.5 · check the addresses](f5-deployment.md#753-check-both-addresses-before-publication) |

<a id="222-check-the-host-copy"></a>

#### 2.2.4 Check the host copy


**Run on** — Host · allocated user · verified package root

Confirm that the two settings file checksums from 2.2.3 matched.

**Expected result** — All adapted checksums pass and the host inputs needed for 2.3 are complete. Stop on a mismatch.

---

<a id="base-02-host-vm-network-and-storage"></a>

<a id="3-set-up-the-host-network-and-storage--base-02"></a>

<a id="23-set-up-the-host-network-and-storage--base-02"></a>

### 2.3. Set up the host network and storage

**Before you start** — Complete step 2.1, reserve addresses and confirm permission to configure networking and NFS. Leave host management unchanged.

The example uses Ubuntu Server 24.04, `libvirtd.service`, a management network with NAT and a routed node network. The [tested host](reference-run.md#what-the-lab-established) ran 22.04.5. Review differences with the host operator. Check [VM sizes](bom.md#hardware-and-virtual-machines) and require unique UUIDs, machine IDs and SSH host keys.

<a id="concrete-example-profile-setup"></a>

<a id="prepare-the-host-networks-and-storage-pool"></a>

#### 2.3.1 Install the host prerequisites

**Run on** — Host · sudo · adapted package root

Back up host settings separately from VM checkpoints. Preserve existing rules. Check both directions for API TCP 6443, kubelet TCP 10250, Calico VXLAN and NFSv4 TCP 2049 between the intended peers.

Check the adapted uplink (`eno12399np0` in the example), BF3 IP, subnets and exports. The guard flushes `opi_bnk_guard`. Stop on ownership changes or conflicts. Other firewall chains can still deny traffic.

**Only if missing** — Install the [Ubuntu libvirt prerequisites](https://documentation.ubuntu.com/server/how-to/virtualisation/libvirt/). If the tools are installed and libvirt is enabled and running, skip to the checks below.

```bash
# Install the virtualization, networking and storage tools for both guests.
sudo apt-get update
sudo apt-get install --no-remove qemu-kvm libvirt-daemon-system libvirt-clients virtinst libosinfo-bin nfs-kernel-server nfs-common nftables python3 curl
# Enable libvirt for this host and subsequent boots.
sudo systemctl enable --now libvirtd.service
```

**All hosts** — Record package revisions in the run BOM. Check that libvirt is enabled and running, then verify KVM support.

```bash
# Verify libvirt and KVM before creating guests.
sudo systemctl is-enabled libvirtd.service
sudo systemctl is-active libvirtd.service
sudo virsh --connect qemu:///system version
sudo virt-host-validate qemu
# Check what the installation created before defining more resources.
sudo virsh --connect qemu:///system net-list --all
sudo virsh --connect qemu:///system pool-list --all
# Record package versions and check the space available for VM storage.
dpkg-query -W qemu-system-x86 libvirt-daemon-system libvirt-clients virtinst libosinfo-bin nfs-kernel-server nftables
df -h /var/lib/libvirt
```

**Expected result** — Hardware virtualization and KVM access pass. Record the installed `qemu-system-x86` version. Document optional warnings such as unknown Secure Guest support separately.

Repeat deferred inventory queries now. Ubuntu packages may start services. Check live exports against the inventory and stop if a service has claimed a reserved resource.

<a id="check-the-management-network-and-disk-pool"></a>

#### 2.3.2 Check the management network and disk pool

**Run on** — Host · sudo · same package root

Use the same `qemu:///system` connection throughout. Check the management network and pool independently.

| State | Action |
| --- | --- |
| Active | Reuse only after the XML, ownership and allocation match. |
| Inactive | Verify the XML and backing mount where applicable. Have the host operator start the matching resource before continuing. |
| Missing | Use only the corresponding creation block below. |
| Different or unclear | Stop and reconcile the allocation with the owner. |

**Missing network only** — Confirm `virbr0` and `192.168.122.0/24` are free before creating `default`.

```bash
# Start the management network now and at boot so guests can obtain leases.
sudo virsh --connect qemu:///system net-define artifacts/baseline/management-network.xml
sudo virsh --connect qemu:///system net-start default
sudo virsh --connect qemu:///system net-autostart default
```

**Missing pool only** — Confirm the target belongs to this allocation and has room for both VMs.

```bash
# Create the disk pool and make it available across host restarts.
sudo install -d -m 0755 /var/lib/libvirt/images
sudo virsh --connect qemu:///system pool-define-as default dir --target /var/lib/libvirt/images
sudo virsh --connect qemu:///system pool-start default
sudo virsh --connect qemu:///system pool-autostart default
```

**All paths** — Require both resources to be active with autostart enabled. Resolve differences with the owner and repeat the checks.

```bash
# Confirm the network and pool are active before creating either VM.
sudo virsh --connect qemu:///system net-info default
sudo virsh --connect qemu:///system pool-info default
# Inspect existing volumes and remaining space to avoid disk conflicts.
sudo virsh --connect qemu:///system vol-list default
df -h /var/lib/libvirt/images
```

Confirm the capacity and available disk paths against the allocation. Stop on conflicts.

<a id="host-forwarding"></a>

<a id="connect-the-vm-network-to-bf3"></a>

#### 2.3.3 Connect the VM network to BF3

**Run on** — Host · sudo · same package root

The [routed network](https://libvirt.org/formatnetwork.html#routed-network-config) carries traffic without NAT. BF3 needs a return route to the VMs. The guard limits forwarded traffic across the uplink to the assigned VM and BF3 addresses.

> [!WARNING]
> The input rule applies to **TCP 2049 across the host**. It drops other clients, including IPv6 clients. Stop if this would interrupt an unrelated NFS service.

**Existing routed network** — Skip creation. Run the shared checks below and stop on a partial or mismatched setup.

**New routed network only** — Confirm the network, bridge, guard table and destination file are unused. Install the guard before adding VM interfaces.

```bash
# Check and load the forwarding rules before routing guest traffic.
sudo install -d -m 0755 /etc/opi-bnk
sudo install -m 0644 artifacts/baseline/node-guard.nft /etc/opi-bnk/node-guard.nft
sudo nft --check --file /etc/opi-bnk/node-guard.nft
sudo nft --file /etc/opi-bnk/node-guard.nft
# Enable IPv4 routing and start the node network so the VMs can reach BF3.
sudo sysctl -w net.ipv4.ip_forward=1
sudo virsh --connect qemu:///system net-define artifacts/baseline/opi-bnk-node.xml
sudo virsh --connect qemu:///system net-start opi-bnk-node
```

<a id="read-host-forwarding"></a>

**Both paths** — Inspect the active routed network, bridge and guard.

```bash
# Check the network definition and the actual IPv4 forwarding setting.
sudo virsh --connect qemu:///system net-info opi-bnk-node
sudo virsh --connect qemu:///system net-dumpxml opi-bnk-node
sysctl -n net.ipv4.ip_forward
# Compare the live bridge and guard with the rules used at the next boot.
ip -4 address show dev virbr-bnk
sudo nft list table inet opi_bnk_guard
sudo cmp artifacts/baseline/node-guard.nft /etc/opi-bnk/node-guard.nft
```

**Expected result** — The active network uses `route` on the assigned uplink. The bridge and subnet match the plan (`10.203.0.1/24` here). Forwarding is `1`. Live rules match the allocation and `cmp` exits silently with code 0. Stop on differences.

> [!NOTE]
> **If you came here from step 4** — [Return to the host route check](baseline-bf3.md#host-route-check) and skip the VM setup below.

---

<a id="choose-one-vm-installation-method"></a>

<a id="4-choose-one-vm-installation-method"></a>

<a id="24-choose-one-vm-installation-method"></a>

### 2.4. Create or reuse the two VMs

<a id="241-choose-between-reuse-and-installation"></a>

#### 2.4.1 Check the VM allocation

**Run on** — Host · sudo · adapted package root

**Existing VMs** — Skip creation. Use the original allocation to [verify both domains](#verify-host-domains).

**New VMs** — Confirm permission to create both guests, the approved Ubuntu release, four unique MAC reservations and both disk paths.

Use `osinfo-query` from [libosinfo-bin](https://packages.ubuntu.com/noble/amd64/libosinfo-bin/filelist) to confirm the guest OS profile on the host. The tested profile was `ubuntu24.04`. If missing, ask the host operator to provide a compatible profile and repeat the check.

```bash
# Check node names and the OS profile before creating either guest.
set -euo pipefail
source ./private/run.env
[[ "$BP_CP1_NODE" = k8s-cp1 && "$BP_WORKER_NODE" = k8s-worker1 ]] || false
[[ "$BP_CP1_DOMAIN" != "$BP_WORKER_DOMAIN" ]] || false
[[ "$BP_OS_VARIANT" =~ ^[A-Za-z0-9][A-Za-z0-9._-]*$ ]] || false
osinfo-query os | awk -v id="$BP_OS_VARIANT" '$1 == id {found=1} END {exit !found}'
# Reject VM names that are invalid or already registered with libvirt.
names=$(sudo virsh --connect qemu:///system list --all --name)
for vm in "$BP_CP1_DOMAIN" "$BP_WORKER_DOMAIN"
do
  [[ "$vm" =~ ^[A-Za-z][A-Za-z0-9._-]*$ ]] || false
  if grep -Fxq "$vm" <<<"$names"
  then
    printf 'Domain already exists: %s\n' "$vm" >&2
    false
  fi
  # Protect existing disks and seed images, including dangling links.
  for path in "/var/lib/libvirt/images/$vm.qcow2" "/var/lib/libvirt/images/$vm-seed.iso"
  do
    sudo test ! -e "$path"
    sudo test ! -L "$path"
  done
done
```

**Expected result** — The OS profile exists and both names, disk paths and seed paths are free. Continue with the [cloud image](#242-cloud-image-with-cloud-init) in this host shell.

<a id="create-two-ubuntu-cloud-guests"></a>

#### 2.4.2 Cloud image with cloud-init

**Run on** — Host · sudo · adapted package root

<a id="prepare-verified-inputs"></a>

**Prepare verified inputs**

Choose a dated Ubuntu 24.04 amd64 image from the [Ubuntu cloud archive](https://cloud-images.ubuntu.com/noble/).
Verify the publisher signature on its checksum list against the trusted
Ubuntu signing key. Record the exact release, filename, URL and SHA-256.
Stage a read-only local copy as `private/noble-server-cloudimg-amd64.img`
and the operator's approved **public** Ed25519 key as `private/operator.pub`.
The account has passwordless sudo on these two dedicated guests. If the
site requires a different access model, review it before generating seeds.

**Only if tools are missing**

```bash
# Install the tools needed to prepare the guest disks and login key.
sudo apt-get install --no-remove cloud-image-utils qemu-utils openssh-client
```

**All cloud images** — Check the tools, image and SSH key on the host.

```bash
# Use the host profile and record tool versions before creating disks.
set -euo pipefail
umask 077
source ./private/run.env
dpkg-query -W cloud-image-utils qemu-utils openssh-client
# Verify the downloaded image against the approved digest before use.
BP_IMAGE="$PWD/private/noble-server-cloudimg-amd64.img"
BP_IMAGE_SHA='<VERIFIED_IMAGE_SHA256>'
printf '%s  %s\n' "$BP_IMAGE_SHA" "$BP_IMAGE" | sha256sum -c -
qemu-img info "$BP_IMAGE"
# Compare the login key fingerprint with the approved operator key.
ssh-keygen -lf private/operator.pub
```

Compare the fingerprint with the operator's approved key. Require one
public key and a standalone qcow2 image without a backing file. Check
volumes, instance IDs and the example MACs against inventory and reservations.

<a id="create-each-vm-once"></a>

**Create each VM once**

**Define the function once on the host.** Copy the whole block into the current Bash shell.
It defines `create_blueprint_guest`. Each call below starts one VM. NIC1 uses DHCP for
management. Configure NIC2 later in [guest networking](#25-configure-guest-networking).

```bash
# Define one guest builder so both VMs follow the same installation steps.
create_blueprint_guest() (
  set -euo pipefail
  # Keep this guest's inputs and output paths separate from the other VM.
  local vm=$1 guest=$2 ram=$3 cpu=$4 size=$5 mgmt=$6 node=$7
  local dir="$PWD/private/seed-$BP_RUN-$vm"
  local disk="/var/lib/libvirt/images/$vm.qcow2"
  local seed="/var/lib/libvirt/images/$vm-seed.iso"
  local names pub path
  # Check the domain name and both file paths again just before creation.
  names=$(sudo virsh --connect qemu:///system list --all --name)
  if grep -Fxq "$vm" <<<"$names"
  then
    printf 'Domain already exists: %s\n' "$vm" >&2
    return 1
  fi
  for path in "$disk" "$seed"
  do
    sudo test ! -e "$path"
    sudo test ! -L "$path"
  done
  # Require distinct MAC addresses and an Ed25519 login key.
  test "$mgmt" != "$node"
  pub=$(awk 'NR == 1 && $1 == "ssh-ed25519" {print $1, $2}' private/operator.pub)
  test -n "$pub"
  mkdir -m 700 "$dir"
  # Prepare cloud-init with the approved public key and DHCP on NIC1.
  cat > "$dir/user-data" <<USERDATA
#cloud-config
hostname: $guest
manage_etc_hosts: true
ssh_pwauth: false
users:
  - name: ubuntu
    groups: [sudo]
    shell: /bin/bash
    sudo: "ALL=(ALL) NOPASSWD:ALL"
    lock_passwd: true
    ssh_authorized_keys:
      - "$pub"
package_update: false
package_upgrade: false
USERDATA
  # Give cloud-init a unique instance ID and match the management NIC by MAC.
  printf 'instance-id: %s-%s\nlocal-hostname: %s\n' "$BP_RUN" "$vm" "$guest" > "$dir/meta-data"
  cat > "$dir/network-config" <<NETWORK
version: 2
ethernets:
  mgmt0:
    match: {macaddress: "$mgmt"}
    dhcp4: true
    dhcp6: false
NETWORK
  # Hash the cloud-init inputs so the seed can be traced to its source.
  sha256sum "$dir/user-data" "$dir/meta-data" "$dir/network-config"
  # Build the seed and a separate writable disk for this guest.
  sudo cloud-localds --network-config="$dir/network-config" "$seed" "$dir/user-data" "$dir/meta-data"
  sudo qemu-img convert -f qcow2 -O qcow2 "$BP_IMAGE" "$disk"
  sudo qemu-img resize "$disk" "$size"
  # Protect the writable disk and record the seed digest for comparison.
  sudo chmod 0600 "$disk"
  sudo chmod 0644 "$seed"
  sudo sha256sum "$seed"
  # Start the guest with both NICs and keep VNC local to the host.
  sudo virt-install --connect qemu:///system --name "$vm" --memory "$ram" --vcpus "$cpu" --import \
    --disk "path=$disk,format=qcow2,bus=virtio" --disk "path=$seed,device=cdrom" \
    --os-variant "$BP_OS_VARIANT" --network "network=default,model=virtio,mac=$mgmt" \
    --network "network=opi-bnk-node,model=virtio,mac=$node" \
    --graphics vnc,listen=127.0.0.1 --noautoconsole
  # Keep startup manual until networking is ready and verify both NICs.
  sudo virsh --connect qemu:///system autostart --disable "$vm"
  sudo virsh --connect qemu:///system domiflist "$vm"
)
```

**Before running either call**, replace the four example MAC addresses with your reservations. Arguments appear in command order.

| Argument | cp1 | worker1 |
| --- | --- | --- |
| 1 · libvirt domain | `BP_CP1_DOMAIN` | `BP_WORKER_DOMAIN` |
| 2 · Guest hostname | `BP_CP1_NODE` | `BP_WORKER_NODE` |
| 3 · RAM (MiB) | 8192 | 32768 |
| 4 · vCPUs | 4 | 16 |
| 5 · Disk | `80G` | `200G` |
| 6 · Management MAC | cp1 NIC1 | worker1 NIC1 |
| 7 · Node network MAC | cp1 NIC2 | worker1 NIC2 |

Keep credentials out of the seed. On failure, stop and inventory partial disks and seeds before any retry.

**Create cp1** on the host.

```bash
# Build the control plane VM with its assigned resources and NIC addresses.
create_blueprint_guest "$BP_CP1_DOMAIN" "$BP_CP1_NODE" 8192 4 80G 52:54:00:81:01:10 52:54:00:81:02:10
```

**Create worker1** only after checking cp1's domain and NICs against the allocation.

```bash
# Create the worker with its own disks and network identities.
create_blueprint_guest "$BP_WORKER_DOMAIN" "$BP_WORKER_NODE" 32768 16 200G 52:54:00:81:01:11 52:54:00:81:02:11
# Find the guest management addresses for SSH access.
sudo virsh --connect qemu:///system net-dhcp-leases default
```

<a id="verify-first-boot"></a>

**Verify first boot**

Match the DHCP leases to NIC1 MAC addresses. Before accepting SSH, compare each host key fingerprint with trusted boot output (for example, the libvirt serial console) or an authenticated inventory. Use the allocated host as a jump host if needed.

<a id="interactive-iso-installation"></a>
<a id="open-vm-console"></a>

<details>
<summary>Open a VM console through the host</summary>

**Run on** — Host · sudo · package root with the host profile loaded

```bash
# Find each guest's VNC display on the host loopback interface.
sudo virsh --connect qemu:///system vncdisplay "$BP_CP1_DOMAIN"
sudo virsh --connect qemu:///system vncdisplay "$BP_WORKER_DOMAIN"
```

Confirm the listener is on loopback. Add 5900 to the display number. For example, `127.0.0.1:1` uses TCP 5901.

**Run on** — Workstation · SSH user · separate terminal

Replace the angle-bracket fields before opening a tunnel to the selected VM.

```bash
# Reach the host's local VNC console through an SSH tunnel.
ssh -N -o ExitOnForwardFailure=yes -L '127.0.0.1:15900:127.0.0.1:<ACTUAL_VNC_TCP_PORT>' '<HOST_USER>@<HOST_SSH_ADDRESS>'
```

Keep the tunnel open. Connect to `127.0.0.1:15900` with a VNC viewer, for example `remote-viewer vnc://127.0.0.1:15900` on Linux or `open vnc://127.0.0.1:15900` on macOS. Close the viewer and tunnel before reusing the port.

**Expected result** — The intended guest is visible. Verify recovery access separately.

</details>

**Run on** — Each guest · sudo · verified management SSH connection

```bash
# Wait for first boot to finish and confirm the guest's identity.
sudo cloud-init status --wait --long
hostname
cat /etc/os-release
cat /etc/machine-id
# Check management connectivity and confirm the root disk has enough space.
ip -brief -4 address
ip -4 route
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS
df -h /
```

**Expected result** — Cloud-init succeeded. Confirm `k8s-cp1` and `k8s-worker1`, distinct machine IDs, correct disk sizes and one management default route per VM. Compare Ubuntu with the BOM. Stop on mismatches. Return to the host for [domain verification](#verify-host-domains).

#### 2.4.3 Verify both domains for all installation paths

<a id="verify-host-domains"></a>

**Run on** — Host · sudo · package root

Compare names, disks and MACs with the allocation. For reused guests, verify the SSH host keys against the original inventory before login.

```bash
# Identify each VM, its writable disk and both network attachments.
set -euo pipefail
source ./private/run.env
for vm in "$BP_CP1_DOMAIN" "$BP_WORKER_DOMAIN"
do
  sudo virsh --connect qemu:///system domblklist "$vm" --details
  sudo virsh --connect qemu:///system domiflist "$vm"
done
```

**Expected result** — NIC1 uses `default` and NIC2 uses `opi-bnk-node` with the assigned MACs. Stop on any mismatch.

> [!NOTE]
> If you came from 2.6, [resume the startup check](#resume-host-startup) in this host shell.

**Next** — Check [guest networking](#25-configure-guest-networking) for both VMs.

---

<a id="guest-networking"></a>

<a id="5-configure-guest-networking"></a>

### 2.5. Configure guest networking

#### 2.5.1 Transfer the package to both guests

**Run on** — Workstation · tester · reviewed working copy

- **New guest** — [Transfer and verify the package](#send-the-archive-to-one-target). Replace `bp-host` with this VM’s verified SSH alias.
- **Reused guest** — Verify the existing package against this run’s manifest. Transfer to a fresh directory if needed. Preserve the old copy.

Confirm each VM’s private profile and run ID.

#### 2.5.2 Identify NIC2 by its MAC address

**Run on** — Each VM · sudo · verified management SSH connection or authenticated console

```bash
# Match NIC names to MAC addresses and inspect the current network settings.
hostname
ip -brief link
ip -brief -4 address
ip -4 route
sudo netplan get
```

Check that `hostname` returns `k8s-cp1` on cp1 and `k8s-worker1` on worker1.
Stop if either hostname differs.
Match NIC2 to the MAC shown by `domiflist` for `opi-bnk-node`. Note both interface names and MACs for [2.5.3](#253-prepare-one-netplan-file-per-vm). Keep the NIC1 management settings and transferred examples unchanged.

| NIC2 state | Next action |
| --- | --- |
| Unconfigured | Prepare a file in 2.5.3. |
| Saved settings match the allocation | Run only the terminal 2 checks in 2.5.4. |
| Partial or conflicting settings | Stop and reconcile the configuration with the owner. |

#### 2.5.3 Prepare one Netplan file per VM

**Run on** — Each VM with unconfigured NIC2 · VM user · package root

Select one source and stay in the same shell through 2.5.4.

**cp1 only**

```bash
# Select the control plane template so NIC2 gets the API address.
BP_NETPLAN_SOURCE='artifacts/baseline/cp1-netplan.yaml.example'
```

**worker1 only**

```bash
# Select the worker template so NIC2 gets its own node address.
BP_NETPLAN_SOURCE='artifacts/baseline/worker1-netplan.yaml.example'
```

**On either VM** — Prepare a new attempt.

```bash
# Edit a private copy for this run and preserve the original template.
set -euo pipefail
source ./private/run.env
# Give every attempt a private directory so a retry preserves earlier files.
BP_NETPLAN_DIR=$(mktemp -d "$PWD/private/netplan-$BP_RUN.XXXXXXXX")
printf 'Netplan attempt directory: %s\n' "$BP_NETPLAN_DIR"
cp "$BP_NETPLAN_SOURCE" "$BP_NETPLAN_DIR/90-opi-bnk-node.yaml"
chmod 600 "$BP_NETPLAN_DIR/90-opi-bnk-node.yaml"
```

Record the printed path. Edit `90-opi-bnk-node.yaml` in that directory. Replace `enp7s0` and `<ACTUAL_NODE_NIC_MAC>` with NIC2’s name and MAC. Check the node address, BF3 `/32` route and host gateway.

Only grep exit code 1 means no placeholder was found. Stop on a match or a read error.

```bash
# Require a clean scan for placeholders. A grep error must also stop the run.
BP_SCAN_RC=0
grep -nE '<[^>]+>|PENDING|WAIT FOR' "$BP_NETPLAN_DIR/90-opi-bnk-node.yaml" || BP_SCAN_RC=$?
test "$BP_SCAN_RC" = 1
# Save the reviewed file's digest to detect edits before installation.
test ! -e "$BP_NETPLAN_DIR/SHA256SUMS"
sha256sum "$BP_NETPLAN_DIR/90-opi-bnk-node.yaml" > "$BP_NETPLAN_DIR/SHA256SUMS"
cat "$BP_NETPLAN_DIR/SHA256SUMS"
```

After reconnecting, verify the VM and run ID, then set `BP_NETPLAN_DIR` to the recorded path. To change a reviewed file, repeat 2.5.3 and keep the original attempt intact.

<a id="test-nic2-with-two-terminals-on-the-same-vm"></a>

#### 2.5.4 Test NIC2 with two terminals on the same VM

For a new configuration, open two SSH connections to the same VM over NIC1. An authenticated console can replace either connection.

> [!WARNING]
> **Confirm a working recovery path first.** The cloud image locks the `ubuntu` password. A VNC screen alone does not let you sign in. Verify an independent console login or a tested host-side recovery procedure with the operator before changing Netplan. Stop if you cannot recover after losing SSH.

| Terminal | What to do |
| --- | --- |
| 1 · original session | Keep `BP_NETPLAN_DIR` from 2.5.3. Start the timed test only when terminal 2 is ready. |
| 2 · independent session | Check the target first. During the 120-second test, verify NIC2, NIC1, DNS and HTTPS. |

**Run on** — Terminal 2 · same VM · VM user · package root

Match the guest, run ID and reserved BF3 address to the profile.

```bash
# Confirm this terminal targets the same VM, run and BF3 address.
set -euo pipefail
source ./private/run.env
hostname
printf 'Run %s, BF3 %s\n' "$BP_RUN" "$BP_BF3_IP"
# Reject an invalid IPv4 address before the timed network test.
python3 -c 'import ipaddress,sys
ipaddress.IPv4Address(sys.argv[1])' "$BP_BF3_IP"
```

If NIC2 is already configured and verified, skip the timed change. Continue with the route and connectivity checks in terminal 2.

> [!WARNING]
> Confirm in terminal 1 only if all checks pass within 120 seconds. On failure, leave the prompt unconfirmed and follow [rollback](#recover-guest-network).

**Run on** — Terminal 1 · original VM session · sudo · new NIC2 configuration only

Check that the destination path is unused. Back up the current configuration and start the timer.

```bash
# Verify the reviewed file and save the current configuration for rollback.
sha256sum -c "$BP_NETPLAN_DIR/SHA256SUMS"
test ! -e "$BP_NETPLAN_DIR/before"
sudo cp -a /etc/netplan "$BP_NETPLAN_DIR/before"
# Install a new file and check that it matches the reviewed copy.
sudo test ! -e /etc/netplan/90-opi-bnk-node.yaml
sudo test ! -L /etc/netplan/90-opi-bnk-node.yaml
sudo install -m 0600 "$BP_NETPLAN_DIR/90-opi-bnk-node.yaml" /etc/netplan/90-opi-bnk-node.yaml
sudo cmp "$BP_NETPLAN_DIR/90-opi-bnk-node.yaml" /etc/netplan/90-opi-bnk-node.yaml
# Validate the settings and allow two minutes to check connectivity.
sudo netplan generate
sudo netplan try --timeout 120
```

<a id="guest-route-check"></a>

**Run on** — Terminal 2 · same VM · VM user · during the prompt or to verify existing settings

Check NIC2 on cp1 (`10.203.0.10/24`) or worker1 (`10.203.0.11/24`) using your assigned values.

```bash
# Verify the selected route to BF3 over NIC2 and the management default route.
ip -brief -4 address
ip -4 route
ip -4 route get "$BP_BF3_IP"
# Check DNS and HTTPS access to the Kubernetes package repository.
getent ahostsv4 pkgs.k8s.io
curl --noproxy '*' --fail --silent --show-error --location --max-time 30 --output /dev/null https://pkgs.k8s.io/core:/stable:/v1.35/deb/Release.key
```

**Expected result** — The BF3 `/32` route uses the host bridge (`10.203.0.1` in this example), NIC2 and its assigned source address. NIC1 retains its default route. DNS and HTTPS work. The route lookup does not send traffic to BF3. Step 4 tests the connection.

**New settings** — Confirm in terminal 1 after the checks pass. Wait for acceptance and repeat the terminal 2 checks. Stop if the expected conditions no longer hold.

**Both paths** — Repeat 2.5 on the other VM. When both guests pass, [continue on the host](#26-configure-host-startup-and-nfs-exports).

<a id="recover-guest-network"></a>

<details>
<summary>Recover from a failed Netplan change</summary>

Leave the prompt unconfirmed. Use the recovery path if SSH fails. If nothing was installed, correct the failure and go to item 4.

1. After a timeout, [verify that Netplan rolled back](https://netplan.readthedocs.io/en/stable/netplan-try/). Check both the live network and the files on disk.
2. Compare with `$BP_NETPLAN_DIR/before`. Stop if the prior state is unclear. Remove only the new `90-opi-bnk-node.yaml` installed by this attempt. Restore any edited original from that backup.
3. Validate with `sudo netplan generate`. If it succeeds, reactivate the restored configuration with `sudo netplan apply`. Confirm NIC1 and SSH access.
4. Preserve the failed attempt. After correcting the cause, repeat 2.5.3 with the same `BP_RUN`. This creates a separate directory for the new file, checksum and backup.

Do not reboot into an unverified configuration.

</details>

---

<a id="host-startup-and-nfs-exports"></a>

<a id="6-configure-host-startup-and-nfs-exports"></a>

### 2.6. Configure host startup and NFS exports

#### 2.6.1 Check the network startup order

**Run on** — Host · sudo · adapted package root

[Verify both domains and disks](#verify-host-domains) before changing startup settings.

<a id="resume-host-startup"></a>

Run the check in the same shell. It stops if either VM is missing.

```bash
# Require two distinct, existing VMs before changing their startup settings.
set -euo pipefail
source ./private/run.env
[[ "$BP_CP1_DOMAIN" != "$BP_WORKER_DOMAIN" ]] || false
sudo virsh --connect qemu:///system dominfo "$BP_CP1_DOMAIN"
sudo virsh --connect qemu:///system dominfo "$BP_WORKER_DOMAIN"
```

Never restart an active network here. The guard must load before network startup.

**Existing service** — Skip installation. Continue with [checks for both paths](#host-startup-both).

**New service only** — Verify the libvirtd model before installing the unit.

```bash
# Enable the boot service that loads forwarding rules before network startup.
sudo test ! -e /etc/systemd/system/opi-bnk-node-network.service
sudo install -m 0644 artifacts/baseline/opi-bnk-node-network.service /etc/systemd/system/opi-bnk-node-network.service
sudo systemctl daemon-reload
sudo systemctl enable opi-bnk-node-network.service
```

<a id="host-startup-both"></a>

**Both paths** — Check the saved unit, guard and enablement before changing autostart.

```bash
# Compare the boot files with the reviewed versions and check service enablement.
sudo cmp artifacts/baseline/opi-bnk-node-network.service /etc/systemd/system/opi-bnk-node-network.service
sudo cmp artifacts/baseline/node-guard.nft /etc/opi-bnk/node-guard.nft
sudo systemctl is-enabled opi-bnk-node-network.service
```

Require two successful comparisons and `enabled`. Check `sudo systemctl cat opi-bnk-node-network.service` for unreviewed overrides. Stop on differences.

Disable libvirt autostart for both VMs and the routed network. Start the VMs manually only after the guarded network is ready.

```bash
# Prevent libvirt from starting guests or the node network out of order.
sudo virsh --connect qemu:///system autostart --disable "$BP_CP1_DOMAIN"
sudo virsh --connect qemu:///system autostart --disable "$BP_WORKER_DOMAIN"
sudo virsh --connect qemu:///system net-autostart --disable opi-bnk-node
# Confirm libvirt will leave both VMs and the routed network stopped at boot.
sudo virsh --connect qemu:///system dominfo "$BP_CP1_DOMAIN"
sudo virsh --connect qemu:///system dominfo "$BP_WORKER_DOMAIN"
sudo virsh --connect qemu:///system net-info opi-bnk-node
```

**Expected result** — Libvirt autostart is disabled for both VMs and the routed network. The boot service is configured to load the guard before starting the network.

#### 2.6.2 Configure and verify the exports

**Run on** — Host · sudo · same package root

Inspect the active exports with `sudo exportfs -v` and check the directories and export definitions on disk. Compare them with the [required access](#export-check).

| State | Action |
| --- | --- |
| Neither export exists | Check both share directories and both `.exports` paths are unused. Run the creation block. |
| Both exports match | Skip creation and verify the active service and permissions below. |
| Partial setup, permission mismatch or another run’s data | **Stop** and reconcile the paths, clients and ownership before writing anything. |

**New exports only** — Verify the expected user and group with `getent passwd 65534` and `getent group 65534` before creating the directories.

```bash
# Separate handoff and F5 storage so each share can have its own permissions.
sudo install -d -m 0755 -o 65534 -g 65534 /srv/nfs/opi-bnk-handoff
sudo install -d -m 0755 /srv/nfs/opi-bnk
sudo install -d -m 0755 /etc/exports.d
# Install the reviewed client permissions for each share.
sudo install -m 0644 artifacts/baseline/opi-bnk-handoff.exports /etc/exports.d/opi-bnk-handoff.exports
sudo install -m 0644 artifacts/baseline/opi-bnk.exports /etc/exports.d/opi-bnk.exports
# Enable NFS and load the two reviewed export definitions.
sudo systemctl enable --now nfs-server.service
sudo exportfs -ra
```

<a id="export-check"></a>

**Both paths** — Check live permissions before moving on.

```bash
# Verify NFS service state, effective clients and directory ownership.
sudo systemctl is-active nfs-server.service
sudo systemctl is-enabled nfs-server.service
sudo exportfs -v
sudo stat -c '%u:%g %a %n' /srv/nfs/opi-bnk-handoff /srv/nfs/opi-bnk
```

**Expected result** — NFS is active and enabled. Before volume provisioning, both directories have mode `0755`. The handoff directory belongs to `65534:65534` and CSI storage to `0:0`. Compare the effective client lists and permissions with the reviewed files.

| Export | Expected access |
| --- | --- |
| Handoff | BF3 writes as UID 65534. `cp1` has read-only access. `worker1` must be denied. |
| CSI storage | Allow only `cp1`, `worker1` and BF3 as NFS clients. `no_root_squash` grants their root users root access within this export. |

<a id="base-03-prepare-the-two-vm-runtimes"></a>
<a id="base-04-initialize-cp1-and-join-worker1"></a>
<a id="base-05-install-bfb-and-verify-bluefield"></a>
<a id="base-06-install-the-updated-client-and-establish-first-trust"></a>
<a id="test-nfs-from-the-actual-clients"></a>

---

## Verify

- [ ] The card, host and VM identities match the allocation. The adapted package passed verification.
- [ ] Both VMs have working management and recovery access, persistent node networking, DNS and HTTPS.
- [ ] The host routes traffic and enforces the intended firewall, startup and NFS policies.

[Step 4](baseline-bf3.md#42-check-both-directions-of-the-management-route--base-02) tests the paths and permissions from the actual clients.


---

[↑ Top](#2-configure-the-host-and-build-the-vms) · [Overview](README.md) · [All steps](README.md#prepare-the-environment) · [References](README.md#references) · [← Previous](start-here.md) · [Next → 3. Build Kubernetes](baseline-cluster.md)
