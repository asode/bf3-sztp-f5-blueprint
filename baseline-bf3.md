# 4. Prepare BlueField

**Step 4 of 9** · [Overview](README.md) · [All steps](README.md#prepare-the-environment) · [References](README.md#references) · [← Previous](baseline-cluster.md) · [Next →](onboarding.md)

Install a clean OS on the assigned BlueField-3 (BF3) and prepare it for Xverse. Check connectivity and credentials, then leave the sZTP client stopped until step 5.

<a id="prerequisites"></a>

## Before you begin

- [The two-node cluster checks](baseline-cluster.md#verify) passed. Keep the two VMs and the NFS server running. Verify access to the selected card’s console before replacing its OS. This guide uses the BF3 console via RShim.
- Confirm the allocated card, backups and authorized outage. Have the approved [BlueField boot bundle (BFB)](bom.md#bluefield-3-and-sztp) and its SHA-256 checksum ready.
- Verify the [client delivery](start-here.md#client-delivery), access to the intended Xverse service and availability of the [cluster dependencies](bom.md#kubernetes-and-networking) before replacing the OS.

<a id="procedure"></a>

## In this step

| Start here | Where you work | What you finish |
| --- | --- | --- |
| [4.1 · Card and OS](#41-verify-the-target-and-install-the-bfb--base-05) | Host ↔ BF3 console | Match the RShim device and verify the installed OS. |
| [4.2 · Routes](#42-check-both-directions-of-the-management-route--base-02) | BF3 → workstation → VMs → host → BF3 | Check both paths to the API and NFS. |
| [4.3 · NFS](#43-test-nfs-access-and-clean-up--base-02) | BF3, VMs and NFS host | Prove allowed and denied access, then remove test mounts. |
| [4.4 · Client](#44-install-the-client-and-leave-it-stopped--base-06) | BF3 → `cp1` | Check the installed client and the two-node cluster. |
| [4.5 · Trust](#45-establish-device-and-server-trust--base-06) | BF3 → Xverse → BF3 | Verify credentials and leave discovery to DHCP. |

[Verify](#verify) · [Pause after installing the client](#442-pre-activation-checkpoint)

> [!NOTE]
> Returning from onboarding? Go straight to [the two path checks](#verify-bf3-paths). Do not reinstall the OS or add a temporary route.

---

<a id="base-05-install-bfb-and-verify-bluefield"></a>

<a id="1-verify-the-target-and-install-the-bfb--base-05"></a>

<a id="41-verify-the-target-and-install-the-bfb--base-05"></a>

### 4.1. Verify the target and install the BFB

#### 4.1.1 Match the card to its RShim interface

**Run on** — Host · sudo · adapted package root

Use the same `BP_RUN` on BF3 and both VMs when prompted.

> [!WARNING]
> **BFB installation replaces the selected DPU operating system.** Use the verified host RShim path. Other methods need separate review. Stop if the target or ownership is uncertain.

Keep the [verified BFB](bom.md#bluefield-3-and-sztp) outside the package. Check its source and SHA-256 before installation.

1. Identify the BF3 card and its corresponding RShim interface using
   the [host inventory](baseline.md#21-identify-and-inventory-the-host--base-01).
2. Release any conflicting BMC RShim ownership.
3. Confirm that the allocated host controls the intended RShim interface.
4. Check the installed `bfb-install` help output for supported arguments.
5. Record any BFB configuration options, including firmware or BMC
   update exclusions, that could affect the resulting baseline.

**Before copying the block**, replace `rshim0` with the interface you verified
in step 2.1. Replace `<ABSOLUTE_IMAGE_DIRECTORY>` with the directory containing the image. Confirm the SHA-256 from the approved
BFB delivery matches the [reference image](bom.md#bluefield-3-and-sztp). These commands inspect the card and check the image. Keep the output
private and stop if the mapping is unclear.

```bash
# Match the PCI device, serial and RShim path before replacing the card's OS.
lspci -Dnn
sudo devlink dev info
sudo grep -E 'DEV_NAME|BOOT_MODE|DEV_INFO' /dev/rshim0/misc
sudo bfb-install --help
# Reject a BFB that differs from the authenticated delivery.
BP_BFB='<ABSOLUTE_IMAGE_DIRECTORY>/bf-bundle-3.5.0-89_26.07_ubuntu-24.04_64k_prod.bfb'
BP_BFB_SHA='<SHA256_FROM_AUTHENTICATED_BFB_DELIVERY>'
printf '%s  %s\n' "$BP_BFB_SHA" "$BP_BFB" | sha256sum -c -
```

Correlate the RShim PCI slot with the allocated card, PFs, serial and
`fw.psid` from the device inventory. Use the independent BMC or the
current BF3 OS to confirm missing fields. Save the running and stored
firmware versions separately, plus the old boot ID if accessible.
A pending firmware change needs an agreed activation plan. Check the
64 KiB Ubuntu bundle selected in the [BOM](bom.md#bluefield-3-and-sztp), not a firmware-only image.

#### 4.1.2 Choose one installation method

**Before installing the BFB**, confirm that you have the credentials or
first-login procedure needed to sign in at the BF3 RShim console.
An SSH public key or the password hash in `bf.cfg` alone is insufficient.

If your site uses `bf.cfg`, obtain it from the administrator in the format supported
by this BFB. Review the intended OS disk, initial access, authorized
public key and firmware/BMC update choices. Store it root-only, mode
0600, outside the package. Protect installer logs and redact credentials.

The reference deployment's file set `ubuntu_PASSWORD` and five update
switches: `UPDATE_BMC_FW`, `UPDATE_CEC_FW`, `UPDATE_DPU_GOLDEN_IMAGE`,
`UPDATE_NIC_FW_GOLDEN_IMAGE` and `UPDATE_CERTIFICATES`. Its `bfb_modify_os`
function installed the operator's SSH public key. NVIDIA describes the file in
[BF-Bundle Installation and Upgrade](https://networking-docs.nvidia.com/doca/archive/3-5-0/bf-bundle-installation-and-upgrade).

**Run on** — Host · sudo · same terminal with the verified `BP_BFB`

**Choose one method for the approved outage.** Device and BMC settings can survive the OS installation.

| Approved setup | Open this option |
| --- | --- |
| Image defaults and a working first-login procedure | [Image defaults](#bfb-defaults) |
| Administrator-supplied `bf.cfg` | [Site configuration](#bfb-site-config) |

Replace `rshim0` with the verified interface. Run the selected command once. Be prepared to wait, for example 15 minutes, for the installer to finish and the card to boot.

<a id="bfb-defaults"></a>

<details>
<summary>Use approved image defaults and the default first-login procedure</summary>

Use this only if both defaults were approved for this card. If the site supplied a configuration, use the other option.

```bash
# Reinstall BF3 from the verified image without a custom first-boot file.
sudo bfb-install --bfb "$BP_BFB" --rshim rshim0
```

</details>

<a id="bfb-site-config"></a>

<details>
<summary>Use a reviewed site configuration (bf.cfg) · reference deployment</summary>

Substitute the absolute path to the protected configuration file.

```bash
# Reinstall the selected BF3 with the approved first-boot configuration.
sudo bfb-install --bfb "$BP_BFB" --rshim rshim0 --config '<ABSOLUTE_APPROVED_BF_CFG_PATH>'
```

</details>

**Both methods** — Save the full installer output and exit code. Use the console first, then authenticated SSH. Keep the console boot sequence for this card.

#### 4.1.3 Verify the first login on the console

**Run on** — BF3 · RShim console for the selected card

For `rshim0` the console is the host device `/dev/rshim0/console`.

Wait for the login prompt and complete the site's first login. Display the
fingerprint of the new SSH host key.

```bash
# Read the key fingerprint at the console to verify the next SSH login.
ssh-keygen -l -E sha256 -f /etc/ssh/ssh_host_ed25519_key.pub
```

#### 4.1.4 Check the SSH host key

**Run on** — Host · SSH client over RShim

RShim gives the host the interface `tmfifo_net0`. The card's default address on it is `192.168.100.2`. NVIDIA describes the interface in [Deploying BlueField Software from Host](https://networking-docs.nvidia.com/bsp/4131/deploying-bluefield-software-from-host).

Compare the ED25519 fingerprint offered by SSH with the console value.
If an earlier installation left a stale entry, remove only that entry
after confirming the replacement. Stop on a mismatch. Keep host key
verification enabled.

#### 4.1.5 Check the running BF3 system

**Run on** — BF3 · verified SSH session

[Check sudo access](start-here.md#sudo-access) and verify the running system before transferring the package.

```bash
# Identify the new boot and verify the installed OS, kernel and page size.
hostname
cat /proc/sys/kernel/random/boot_id
cat /etc/os-release
cat /etc/mlnx-release
uname -mr
getconf PAGESIZE
# Check the root filesystem, card firmware and required packages.
findmnt --target /
sudo devlink dev info
dpkg-query -W doca-runtime nfs-common
# Check the management address and routes before testing connectivity.
ip -brief -4 address
ip -4 route
# Reject leftover cluster, onboarding or route files from an earlier run.
sudo test ! -e /etc/kubernetes/kubelet.conf
sudo test ! -e /var/lib/opi-bnk-onboard
sudo test ! -e /etc/netplan/90-opi-bnk-node-route.yaml
```

**Expected result** — Check each item against the approved baseline.

- **Boot** — Linux is ready on the selected card. Require a different boot ID if the old one was available. Otherwise record the old ID as `UNKNOWN` and match the current ID to the successful installer result and console sequence. Stop if the boot cannot be tied to this installation.
- **System** — The root filesystem is on the expected device. The BFB build, OS and kernel match. Expect `aarch64` and `65536` bytes per page. No previous onboarding state remains.
- **Software** — Compare firmware again. Confirm the DOCA 3.5.0 release family and record the original DOCA apt source.

Leave `doca/latest` as delivered when testing the payload's version lock. Avoid a general upgrade before the APT stage. If `nfs-common` is missing, review the package transaction for kernel or DOCA changes before installing it.

<a id="bf3-startup-diagnostics"></a>

If any unit reports a failure or pending firmware, use the current boot journal and confirmed card identity.
Record each failed unit, its effect and the owner's decision before continuing.

| Symptom | Check and decision |
| --- | --- |
| `bfvcheck` reports a mismatch | Compare running and pending firmware with the approved BFB and card inventory. A pending chassis power cycle needs a separate maintenance decision. |
| `tee-supplicant` cannot open OP-TEE | Check whether this image and the selected trust procedure require that device. Stop if a required service or trust check is affected. |
| A NetworkManager or systemd-networkd startup wait fails | Identify which service manages the OOB link. Verify its DHCP address, DNS, [time](#check-bf3-time) and access to Xverse and package repositories. Check [both cluster routes](#verify-bf3-paths) at the stage specified in step 4.2. Stop if a required path fails. |

---

<a id="finish-base-02-routing-and-nfs"></a>

<a id="2-check-both-directions-of-the-management-route--base-02"></a>

<a id="42-check-both-directions-of-the-management-route--base-02"></a>

### 4.2. Check both directions of the management route

The commands in 4.2 and 4.3 use the example node network `10.203.0.0/24` and its host bridge `10.203.0.1`. Replace both with your values from [2.2.1](baseline.md#221-adapt-the-files) on every line.

#### 4.2.1 Confirm the OOB address

**Run on** — BF3 · operator

In the address listing from 4.1.5, find the interface that carries `BP_BF3_IP`. In the reference run it was `oob_net0`. Set `BP_OOB` to that name in the workstation's `private/run.env`. Step 4.2.2 sends the file to BF3. Read the interface's MAC from `/sys/class/net/<interface>/address`.

**Before testing connectivity** — Obtain confirmation of the OOB reservation from the DHCP owner or an approved reservation record. Compare the reservation key, active OOB MAC and assigned address with `BP_BF3_IP` and the approved allocation. A single lease or offer cannot establish a reservation. Stop if confirmation is missing or any value differs. Keep the confirmation with your run records.

#### 4.2.2 Send the package to BF3

**Run on** — Workstation · tester · working copy

Have the BF3 operator verify the SSH destination. [Transfer the package](baseline.md#send-the-archive-to-one-target) and confirm BF3’s `private/run.env` uses the same `BP_RUN` as both VMs.

#### 4.2.3 Check both VM routes

**Run on** — Each VM · operator · package root

Load its profile and check `ip -4 route get "$BP_BF3_IP"`. Require the NIC2 address as source via the host’s node bridge.

#### 4.2.4 Check host forwarding

<a id="host-route-check"></a>

**Run on** — Host · sudo · package root

[Repeat the host network checks from step 2](baseline.md#read-host-forwarding) and return here. Use the reviewed host profile to check the route to the BF3 reservation.

```bash
# Verify that the host can forward packets back to BF3.
set -euo pipefail
source ./private/run.env
ip -4 route get "$BP_BF3_IP"
```

Require forwarding value `1`, a route to `BP_BF3_IP` on the allocated uplink and both VM addresses on the node bridge. Verify that the live guard allows those VM addresses to reach the reserved BF3 address in both directions and rejects other forwarded traffic crossing the bridge. Stop on a wrong interface, address or missing rule.

#### 4.2.5 Check the BF3 routing table

**Run on** — BF3 · sudo · adapted package root

**Before adding a route**, confirm the reserved OOB IP and the `mlxbf_gige` driver. Record the gateway, interface and source IP selected for each destination. Stop on a failed lookup and diagnose connectivity before changing routes.

```bash
# Identify the management interface and driver before changing routes.
set -euo pipefail
source ./private/run.env
ip -brief -4 address show dev "$BP_OOB"
readlink -f "/sys/class/net/$BP_OOB/device/driver"
# Check how BF3 would reach the API and NFS before adding a test route.
ip -4 route get "$BP_API_IP"
ip -4 route get 10.203.0.1
```

Compare both lookups with the routing table from 4.1, especially if there are multiple default routes.

| Route to the API and NFS server | Action |
| --- | --- |
| Both show next hop `BP_API_GATEWAY`, device `BP_OOB` and source `BP_BF3_IP` | [Verify both paths](#verify-bf3-paths) now. |
| The cluster network route is missing, so a lookup falls back to a default route with another next hop | Add the temporary route below, then verify both paths. |
| A specific route conflicts, the OOB address or driver is wrong, or either path is unclear | Stop and review the [network checks](#bf3-startup-diagnostics) with the network owner. |

**Temporary route for step 4 only** — Run this block only for the second row above.

```bash
# Add a temporary route through the host to test cluster connectivity.
sudo ip route add 10.203.0.0/24 via "$BP_API_GATEWAY" dev "$BP_OOB"
```

<a id="verify-bf3-paths"></a>

#### 4.2.6 Test the API and NFS paths

**Run on** — BF3 · sudo · same shell with the reviewed profile

Verify both paths now and again after post’s ROUTE phase. From step 5, run only this block in the BF3 shell with the reviewed profile loaded. Never add a temporary route to pass that check.

```bash
# Verify the selected gateway and source IP for both destinations.
ip -4 route get "$BP_API_IP"
ip -4 route get 10.203.0.1
# Test the API and NFS TCP ports with a ten-second limit per connection.
timeout 10 bash -c 'exec 3<>/dev/tcp/"$1"/6443' bash "$BP_API_IP"
timeout 10 bash -c 'exec 3<>/dev/tcp/10.203.0.1/2049'
```

**Expected result** — Both routes use next hop `BP_API_GATEWAY`, `BP_OOB` and source `BP_BF3_IP`. The two TCP checks (API 6443 and NFS 2049) succeed silently with exit code 0. ICMP alone cannot confirm them.

The temporary route disappears on reboot. DHCP, DNS, Xverse, NTP and APT must work without it. Resolve any bootstrap dependency on that route before the boot test. Post creates the persistent route in `/etc/netplan/90-opi-bnk-node-route.yaml` before JOIN.

> [!NOTE]
> **From step 5** — After verifying the persistent route and both TCP connections, [return to post acceptance](onboarding.md#post-live-checked). Skip the NFS preflight on this visit.

---

<a id="test-nfs-from-the-actual-clients"></a>

<a id="3-test-nfs-access-and-clean-up--base-02"></a>

<a id="43-test-nfs-access-and-clean-up--base-02"></a>

### 4.3. Test NFS access and clean up

BF3 publishes the handoff for `cp1` to read. The separate CSI share stores
F5 data. Test the shares separately because they grant different access.

Use the same `BP_RUN`, fresh empty directories and the approved NFS paths.
Install `nfs-common` on BF3 if needed. Record source IPs and negotiated NFS versions.
Stop if an expected read or write fails. Keep the handoff marker through the server check.

| Order | Machine | Required result |
| --- | --- | --- |
| 1 | BF3 → `cp1` | BF3 writes a marker over NFSv4.2/TCP (`rw`). `cp1` reads it over a read-only mount (`ro`). |
| 2 | cp1, worker1 and BF3 | Each writes and reads its own marker on the separate NFSv4.1 CSI export |
| 3 | worker1 → NFS host | Handoff mount denied with [matching server evidence](#verify-a-hidden-nfs-export) |
| 4 | `cp1` → BF3 | `cp1` reads the marker again and unmounts. BF3 removes its marker and unmounts last. |

#### 4.3.1 Write a handoff marker on BF3

**Run on** — BF3 · sudo · package root

Create one non-secret marker in the handoff export.

```bash
# Mount the handoff share on BF3 to test the writer's access.
set -euo pipefail
source ./private/run.env
sudo mkdir "/mnt/bp-handoff-$BP_RUN"
sudo timeout 30 mount -t nfs4 -o vers=4.2,proto=tcp,rw "$BP_HANDOFF_SOURCE" "/mnt/bp-handoff-$BP_RUN"
# Publish a readable marker so cp1 can verify the same export.
printf '%s\n' "$BP_RUN" | sudo tee "/mnt/bp-handoff-$BP_RUN/base-$BP_RUN.txt"
sudo chmod 0644 "/mnt/bp-handoff-$BP_RUN/base-$BP_RUN.txt"
findmnt --mountpoint "/mnt/bp-handoff-$BP_RUN" --output SOURCE,TARGET,FSTYPE,OPTIONS
```

#### 4.3.2 Read the marker on cp1

**Run on** — `cp1` · sudo · package root

Read the same marker while the BF3 mount stays active.

```bash
# Mount the handoff share read-only to test the control plane's access.
set -euo pipefail
source ./private/run.env
sudo mkdir "/mnt/bp-handoff-$BP_RUN"
sudo timeout 30 mount -t nfs4 -o vers=4.2,proto=tcp,ro "$BP_HANDOFF_SOURCE" "/mnt/bp-handoff-$BP_RUN"
# Match the BF3 marker and inspect the negotiated mount options.
test "$(sudo cat "/mnt/bp-handoff-$BP_RUN/base-$BP_RUN.txt")" = "$BP_RUN"
findmnt --mountpoint "/mnt/bp-handoff-$BP_RUN" --output SOURCE,TARGET,FSTYPE,OPTIONS
```

Keep both approved mounts and the marker available through the worker
test. Confirm the BF3 mount is `rw` and the cp1 mount is `ro`.

#### 4.3.3 Test the CSI share on all three nodes

**Run on** — `cp1`, `worker1` and BF3 · sudo · package root on each

Verify the separate CSI export.

```bash
# Check that this node can mount the separate F5 storage share.
set -euo pipefail
source ./private/run.env
sudo mkdir "/mnt/bp-csi-$BP_RUN"
sudo timeout 30 mount -t nfs4 -o vers=4.1,rw 10.203.0.1:/srv/nfs/opi-bnk "/mnt/bp-csi-$BP_RUN"
findmnt --mountpoint "/mnt/bp-csi-$BP_RUN" --output SOURCE,TARGET,FSTYPE,OPTIONS
# Write and read a host-specific marker to test storage access.
BP_NFS_MARKER="/mnt/bp-csi-$BP_RUN/base-$BP_RUN-$(hostname).txt"
printf '%s\n' "$BP_RUN" | sudo tee "$BP_NFS_MARKER"
test "$(sudo cat "$BP_NFS_MARKER")" = "$BP_RUN"
# Remove only this node's marker and release its test mount.
sudo rm -- "$BP_NFS_MARKER"
sudo umount "/mnt/bp-csi-$BP_RUN"
sudo rmdir "/mnt/bp-csi-$BP_RUN"
```

#### 4.3.4 Confirm worker1 cannot mount the handoff

**Run on** — `worker1` · sudo · same shell, after the CSI test passes

Here the handoff mount **must fail**. The block checks for mount exit code 32.
Confirm the reason on the NFS host before accepting the result.

```bash
# Test whether worker1 is denied access to the handoff share.
(
set -eu
# Check the source route so a routing failure cannot count as denial.
ip -4 route get 10.203.0.1
sudo mkdir "/mnt/bp-denied-$BP_RUN"
# Save the mount result so an unexpected success fails the test.
BP_DENIED_RC=0
# Try a read-only mount and release it immediately if access succeeds.
if sudo timeout 30 mount -t nfs4 -o vers=4.2,proto=tcp,ro "$BP_HANDOFF_SOURCE" "/mnt/bp-denied-$BP_RUN"
then
  printf '%s\n' 'FAIL: worker1 unexpectedly mounted the handoff export' >&2
  sudo umount "/mnt/bp-denied-$BP_RUN"
else
  BP_DENIED_RC=$?
  printf 'Mount RC=%s\n' "$BP_DENIED_RC"
fi
# Clean up and check the exit code. Confirm the reason on the server as well.
sudo rmdir "/mnt/bp-denied-$BP_RUN"
test "$BP_DENIED_RC" = 32
)
```

#### 4.3.5 Match the denial to the server policy

**Run on** — NFS host · server operator with sudo

Compare the live policy with the worker result.

If the worker sees a hidden path,
collect [the matching server entry](#verify-a-hidden-nfs-export)
immediately, before cleanup.

<a id="verify-a-hidden-nfs-export"></a>

Keep server data private. Match the exact export, worker source address and time.

```bash
# Check the export policy and cache to explain a hidden NFS path.
sudo exportfs -v
sudo cat /proc/fs/nfsd/exports
sudo cat /proc/net/rpc/nfsd.export/content
```

A hidden path has a matching negative lookup. If it is missing, request an equivalent
server trace or leave the result inconclusive. A missing file, network
timeout or mount RC alone cannot prove access control.

| Worker result | Decision |
| --- | --- |
| Successful mount | FAIL. Investigate the export policy before continuing. |
| Server explicitly denies access, RC 32 | Require the correct worker source IP, live export restrictions and successful controls below. |
| Server returns `No such file or directory`, RC 32 | Also require a matching negative server lookup for that worker and exact export during this test. For this profile the expected Linux cache entry is `# /srv/nfs/opi-bnk-handoff 10.203.0.11()`. |
| Timeout, generic error, wrong source/path, conflicting or missing evidence | INCONCLUSIVE. Resolve and repeat the controls. RC 32 alone cannot establish denial. |

Require the same host and exact handoff path, BF3 write, cp1 read of the
same marker, worker CSI read/write and live policy allowing handoff only
to BF3 and cp1. If the cache is unavailable for a hidden path, obtain an
equivalent server trace from the owner or leave the check open.

#### 4.3.6 Recheck and unmount on cp1

**Run on** — `cp1` · sudo · original shell with `BP_RUN`

Recheck the marker and release this mount first.

```bash
# Verify the marker once more and release the reader before BF3 removes it.
test "$(sudo cat "/mnt/bp-handoff-$BP_RUN/base-$BP_RUN.txt")" = "$BP_RUN"
sudo umount "/mnt/bp-handoff-$BP_RUN"
sudo rmdir "/mnt/bp-handoff-$BP_RUN"
```

#### 4.3.7 Remove the marker and unmount on BF3

**Run on** — BF3 · sudo · original shell with `BP_RUN`

Verify the source before removing only this attempt’s marker.

```bash
# Check the mount source and remove only this run's marker before unmounting.
findmnt --mountpoint "/mnt/bp-handoff-$BP_RUN" --output SOURCE,TARGET,FSTYPE,OPTIONS
sudo rm -- "/mnt/bp-handoff-$BP_RUN/base-$BP_RUN.txt"
sudo umount "/mnt/bp-handoff-$BP_RUN"
sudo rmdir "/mnt/bp-handoff-$BP_RUN"
```

**Expected result** — BF3 wrote the handoff marker, `cp1` read it, and `worker1` could access only the CSI share. All three CSI checks passed. Confirm both routes still work and all test mounts are gone.

On failure, inventory lingering mounts and arrange normal cleanup of this attempt’s resources. Never force an unmount.

---

<a id="base-06-install-the-updated-client-and-establish-first-trust"></a>

<a id="4-install-the-client-and-leave-it-stopped--base-06"></a>

<a id="44-install-the-client-and-leave-it-stopped--base-06"></a>

### 4.4. Install the client and leave it stopped

<a id="install-the-selected-arm64-delivery"></a>

#### 4.4.1 Install the selected ARM64 delivery

Start with a clean OS and completed route and NFS checks. Confirm the [client delivery](start-here.md#client-delivery) includes both approved checksums and instructions for this revision. Stop if anything is missing.

**Run on** — BF3 · sudo · transferred package root

Stage `sztp-client` and `sztp-client.service` in a protected
`private/client/` directory. Substitute both hashes from the authenticated
delivery. Use the commands below for the illustrated paths only. Confirm
no existing unit, drop-ins, service triggers or inherited state. Any
conflict requires operator review before installation.

```bash
# Stop on errors to avoid installing an unverified client.
set -euo pipefail
# Check the architecture and both delivered files before installation.
test "$(uname -m)" = aarch64
BP_BINARY_SHA='<APPROVED_ARM64_SHA256>'
BP_UNIT_SHA='<APPROVED_UNIT_SHA256>'
printf '%s  %s\n' "$BP_BINARY_SHA" private/client/sztp-client "$BP_UNIT_SHA" private/client/sztp-client.service | sha256sum -c -
# Stop if an earlier installation or client state is present.
test "$(systemctl show -p LoadState --value sztp-client.service)" = not-found
for path in /usr/local/bin/sztp-client /etc/systemd/system/sztp-client.service /etc/sztp-client /var/lib/sztp-client
do
  sudo test ! -e "$path"
  sudo test ! -L "$path"
done
# Install the client and register its unit without starting the service.
sudo install -d -o root -g root -m 0700 /etc/sztp-client /etc/sztp-client/certs /var/lib/sztp-client
sudo install -o root -g root -m 0755 private/client/sztp-client /usr/local/bin/sztp-client
sudo install -o root -g root -m 0644 private/client/sztp-client.service /etc/systemd/system/sztp-client.service
sudo systemctl daemon-reload
# Check the loaded unit and installed hashes before trusting the client.
sudo systemctl show sztp-client.service -p FragmentPath -p DropInPaths -p LoadState -p ActiveState -p UnitFileState -p ExecMainStartTimestamp
sudo sha256sum /usr/local/bin/sztp-client /etc/systemd/system/sztp-client.service
/usr/local/bin/sztp-client --help
```

**Expected result** — Installed hashes match the approved binary and unit checksums. Install the matching license files
according to the distribution instructions. Confirm `loaded`, `inactive`,
`disabled`, no unexpected drop-ins and no previous start timestamp.
Verify the unit selects the intended config and protected persistent
directory. Do not start or enable it here.

<a id="pre-activation-checkpoint"></a>

#### 4.4.2 Pre-activation checkpoint

**Run on** — `cp1` · sudo · package root

Verify the cluster before preparing credentials. If you are pausing here, leave the client stopped.

1. [Recheck both nodes and Calico](baseline-cluster.md#337-check-the-two-node-names-and-labels). Require exactly two Ready nodes with the correct InternalIPs.
2. Record the route and NFS results, BF3 identity, boot ID, clock, installed client and stopped service.
3. If another operator needs them, share only the [non-secret pre settings](onboarding.md#53-save-and-verify-the-device-settings--xverse-02) through the approved channel. Wait until [step 5.2](onboarding.md#create-the-join-token) to create the short-lived token.

[Continue with device registration and trust](#45-establish-device-and-server-trust--base-06).

---

<a id="establish-initial-trust"></a>

<a id="5-establish-device-and-server-trust--base-06"></a>

<a id="45-establish-device-and-server-trust--base-06"></a>

### 4.5. Establish device and server trust

#### 4.5.1 Identify the two serial numbers

**Run on** — BF3 · sudo · protected console

Match the PCI mapping and PSID to the allocation. Read the two serial numbers below on the same card. They can differ. Keep both private.

| Read on BF3 | Use for |
| --- | --- |
| DMI product serial from `/sys/class/dmi/id/product_serial` | Xverse device registration and client certificate binding |
| Card `serial_number` from `devlink dev info` | Compare with `BP_SERIAL` from 2.1.2 and stop on a difference. It also names the NFS handoff path |

#### 4.5.2 Register or verify the device

<a id="register-device"></a>

**Run on** — Xverse web interface · authorized operator with the BF3 operator

Sign in to Xverse and find the BlueField-3 by its **DMI product serial number**.

- **New device** — Select **Add Device → Data Processing Unit → Continue**. Choose the assigned region and site. Enter a device title, the DMI product serial and a unique device password. Save once. If the list is empty after a successful save, reload the dashboard and look up the serial before trying to add anything. Reopen the record and confirm the serial and `Unconfigured` state or the documented equivalent for this release.
- **Existing device** — Verify the allocation, serial and credential binding. Stop on a duplicate, another owner or an unexpected activation. Do not delete or register the device again.

Deliver the device reference, approved server address and credential instructions to the BF3 operator over a protected channel. [Select the service and activate](onboarding.md#51-confirm-the-device-and-service--xverse-01) only in step 5.

#### 4.5.3 Check time before TLS

<a id="check-bf3-time"></a>

**Run on** — BF3 · sudo · protected console

Confirm the approved Xverse endpoint is reachable and check time **before TLS**.

```bash
# Check UTC time and synchronization before validating TLS certificates.
date -u
timedatectl status
```

**NTPsec only** — Check the daemon directly even if `timedatectl` reports
`System clock synchronized: no`. If your site uses another time service,
verify synchronization with its own tools before continuing to server trust.

```bash
# Check NTP peers and wait briefly for synchronization.
ntpq -pn
sudo ntpwait -v -n 3 -s 2
# Inspect leap status, stratum and offset against the onboarding limits.
ntpq -n -c 'rv 0 leap,stratum,offset'
```

**Expected result with NTPsec** — `ntpwait` exits 0. For the tested post
script, `leap` is `00`, `01` or `10`, `stratum` is 1–15 and `offset` is a
finite value between −1000 and +1000 ms, inclusive. The first `ntpwait` can
exit 1 soon after boot. Be prepared to wait, for example six minutes from
boot, and repeat the check until it exits 0. Stop before TLS if you cannot confirm
synchronization. Post checks time again during onboarding.

#### 4.5.4 Install the credentials and client configuration

**Run on** — BF3 · sudo · protected credential directory

1. **Verify the server.** Obtain the HTTPS endpoint, CA chain and trust-anchor SHA-256 from the Xverse operator over an authenticated channel. Verify the fingerprint out of band. Check the server chain and hostname. Keep TLS verification enabled.
2. **Confirm the device identity.** Verify the device issuer and how Xverse binds the certificate to its serial and password record. Stop if the binding is missing.
3. **Prepare the device certificate.** In Xverse, open the matching device’s actions menu and select **Download Certificates** if available. Move the download to a private directory. Use the credentials issued for this device. Transfer the certificate, private key and CA chain over a protected channel. If the issuer requires a signing request, generate the key on BF3 and send only the request. Check the subject, subject alternative names, issuer, validity and client-auth usage. Verify the certificate and key have the same public key. Record only public fingerprints.
4. **Install the files.** Use `root:root` ownership and the permissions below.

| Path on BF3 | Mode |
| --- | --- |
| `/etc/sztp-client` and `/etc/sztp-client/certs` | `0700` |
| `/etc/sztp-client/config.yaml`, device certificate, private key and server trust anchor | `0600` |

For the [reference client](bom.md#bluefield-3-and-sztp), create `/etc/sztp-client/config.yaml` privately. Use the **device password** from registration. Check that `cert_chain.pem` contains the approved server trust anchor.

```yaml
insecure: false
debug: false
password: "<DEVICE_PASSWORD>"
private-key: /etc/sztp-client/certs/device_private_key.pem
end-entity-cert: /etc/sztp-client/certs/device_cert.pem
trust-anchor-cert: /etc/sztp-client/certs/cert_chain.pem
```

1. Leave out `server` and `serial`. The client must discover the server through DHCPv4 option 143 and read the device serial from DMI.
2. Check the effective systemd unit, drop-ins and wrappers for a `--server` override. The reference unit runs `/usr/local/bin/sztp-client --config=/etc/sztp-client/config.yaml`. Stop if any endpoint is preset.
3. Confirm that the DHCP administrator set the address in the [BF3 reservation](start-here.md#123-arrange-dhcpv4-option-143). In step 5, compare the discovered endpoint with the option 143 endpoint approved by the DHCP owner.

Confirm that the protected state directory is writable by the service with no inherited completion record. Never delete existing state to simulate a clean device.

On **BF3**, before handing over the device, verify metadata without
dumping credential contents. Check the actual certificate paths privately.

```bash
# Check file access and configuration presence without printing credentials.
sudo stat -c '%U:%G %a %n' /etc/sztp-client /etc/sztp-client/certs /etc/sztp-client/config.yaml /var/lib/sztp-client
sudo test -s /etc/sztp-client/config.yaml
# Confirm a fresh start is possible and the client has not run yet.
sudo test ! -e /var/lib/sztp-client/onboarded.json
sudo systemctl show sztp-client.service -p ActiveState -p UnitFileState -p ExecMainStartTimestamp
```

**Expected result** — The approved files have the required ownership and modes, trust is verified and the client is still stopped.

---

## Verify

- [ ] The intended BF3 is running the approved image with no previous onboarding state.
- [ ] Both cluster nodes remain `Ready`. The management address, routes, API and NFS checks passed. Test mounts are gone.
- [ ] Time, registration and credentials are verified. No bootstrap server is preset.
- [ ] The client is `disabled` and `inactive`. Leave it stopped until step 5.


---

[↑ Top](#4-prepare-bluefield) · [Overview](README.md) · [All steps](README.md#prepare-the-environment) · [References](README.md#references) · [← Previous](baseline-cluster.md) · [Next → 5. Onboard BlueField-3 with sZTP](onboarding.md)
