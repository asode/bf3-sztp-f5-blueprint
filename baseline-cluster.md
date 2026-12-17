# 3. Build Kubernetes

**Step 3 of 9** · [Overview](README.md) · [All steps](README.md#prepare-the-environment) · [References](README.md#references) · [← Previous](baseline.md) · [Next →](baseline-bf3.md)

Build a two-node cluster so BF3 can join it in step 5. Check Pod connectivity, Services and DNS in both directions.

<a id="prerequisites"></a>

## Before you begin

- Both VMs have the [network, recovery access and reviewed profile from step 2](baseline.md#verify). BF3 routing and NFS checks follow in step 4.

<a id="procedure"></a>

## In this step

| Start here | Where you work | What you finish |
| --- | --- | --- |
| [3.1 · VM runtimes](#31-prepare-both-vm-runtimes--base-03) | Both VMs | Match the runtime and Kubernetes packages. |
| [3.2 · Control plane](#32-initialize-the-control-plane-and-install-calico--base-04) | `cp1` | Initialize the new cluster once and install Calico. |
| [3.3 · Worker](#33-prepare-and-join-worker1--base-04) | `worker1` ↔ `cp1` | Join the worker, revoke its token and verify both nodes. |
| [3.4 · Network](#34-verify-cluster-networking--base-04) | `cp1` | Run all nine probes and remove only this run’s resources. |

[Node checks](#wait-for-both-nodes) · [Verify](#verify)

---

<a id="base-03-prepare-the-two-vm-runtimes"></a>
<a id="1-prepare-both-vm-runtimes--base-03"></a>

<a id="31-prepare-both-vm-runtimes--base-03"></a>

### 3.1. Prepare both VM runtimes

**Run on** — `cp1` and `worker1` · sudo · adapted package root

Follow the [terminal checks](start-here.md#14-check-every-new-terminal-or-phase) on each VM. Finish 3.1 on both before initializing `cp1`. Keep each VM’s backups on that VM.

<a id="1-install-the-required-packages"></a>
<a id="install-the-required-packages"></a>

#### 3.1.1 Install the required packages

**Run on** — Each VM · sudo · adapted package root

[Check sudo access](start-here.md#sudo-access). Check the available versions on each VM before installing anything.

```bash
# Refresh the indexes and check which Ubuntu repositories supply each version.
sudo apt-get update
apt-cache policy containerd runc
```

**Stop** unless the version tables include both revisions below. Check `noble-updates` and `noble-security` if one is missing. Do not substitute the current candidate.

```bash
# Install the tested runtime, NFS client and administration tools.
sudo apt-get install --no-remove \
  containerd=2.2.1-0ubuntu1~24.04.3 runc=1.3.4-0ubuntu1~24.04.1 \
  nfs-common ca-certificates curl gnupg conntrack socat python3 nano less
```

On `worker1`, continue to [3.1.2](#312-create-the-working-directory-and-configure-kernel-settings).

**Run on** — `cp1` only · sudo · same directory

```bash
# Add chart tools and verify the tools needed for handoff and deployment.
sudo apt-get install --no-remove make patch
command -v python3
command -v make
command -v patch
dpkg-query -W python3 make patch
```

<a id="2-create-the-working-directory-and-configure-kernel-settings"></a>
<a id="create-the-working-directory-and-configure-kernel-settings"></a>

#### 3.1.2 Create the working directory and configure kernel settings

**Run on** — Each VM · sudo · same package root

**First use** — Create the directory once on each VM. After a disconnect, [reopen it](#321-restore-the-shell-after-reconnecting) and resume at the first incomplete task.

```bash
# Keep settings and backups private to this VM and run.
set -euo pipefail
source ./private/run.env
umask 077
BP_RUNTIME_DIR="$PWD/private/runtime-$BP_RUN"
mkdir "$BP_RUNTIME_DIR"
```

**New or resumed** — Prepare the two local files.

```bash
# Reload the container and bridge modules automatically at boot.
printf 'overlay\nbr_netfilter\n' > "$BP_RUNTIME_DIR/modules.conf"

# Let firewall rules see bridged packets and allow IPv4 forwarding.
cat > "$BP_RUNTIME_DIR/sysctl.conf" <<'SYSCTL'
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward = 1
SYSCTL
```

Install missing files only. If either live file differs from the prepared copy, stop and review the difference before changing the VM.

```bash
# Check both destinations before writing either one. Never replace a symlink.
modules=/etc/modules-load.d/opi-kubernetes.conf
settings=/etc/sysctl.d/90-opi-kubernetes.conf
test -x /etc/modules-load.d
test -x /etc/sysctl.d
test ! -L "$modules"
test ! -L "$settings"
if test -e "$modules"
then
  test -f "$modules"
  sudo cmp "$BP_RUNTIME_DIR/modules.conf" "$modules"
fi
if test -e "$settings"
then
  test -f "$settings"
  sudo cmp "$BP_RUNTIME_DIR/sysctl.conf" "$settings"
fi

# Retain matching files on a retry and apply the reviewed settings now.
test -e "$modules" || sudo install -m 0644 "$BP_RUNTIME_DIR/modules.conf" "$modules"
test -e "$settings" || sudo install -m 0644 "$BP_RUNTIME_DIR/sysctl.conf" "$settings"
sudo modprobe overlay
sudo modprobe br_netfilter
sudo sysctl -p "$settings"
# Check the live kernel values before configuring Kubernetes.
sysctl net.bridge.bridge-nf-call-iptables net.bridge.bridge-nf-call-ip6tables net.ipv4.ip_forward
```

**Expected result** — All three kernel settings are `1`.

<a id="disable-only-this-vms-swap"></a>
<a id="3-disable-swap-on-each-vm"></a>
<a id="disable-swap-on-each-vm"></a>

#### 3.1.3 Disable swap on each VM

**Run on** — Each VM · sudo · same shell

Inspect active swap and persistent entries on each VM.

```bash
# Find active swap and any entries that would restore it at boot.
cat /proc/swaps
sudo swapon --show=NAME,TYPE,SIZE,USED
awk '$1 !~ /^#/ && $3 == "swap"' /etc/fstab
```

| What you found | Next action |
| --- | --- |
| No active or persistent swap | [Continue to containerd](#314-configure-containerd-221). |
| zram or service-managed swap | Ask the operator for the approved procedure. |
| A persistent swap entry in `fstab` | Resolve its UUID on this VM, then back up and edit the file below. |
| Only active swap with no persistent entry | [Check the mount table](#verify-swap-table) without editing it. |

<details>
<summary>Active or persistent swap · Disable only the identified sources</summary>

**Persistent entries only** — Comment out only the entries you verified on this VM.

```bash
# Back up the mount table before disabling automatic swap activation.
test ! -e "$BP_RUNTIME_DIR/fstab.before"
sudo cp -a /etc/fstab "$BP_RUNTIME_DIR/fstab.before"
sudoedit /etc/fstab
```

<a id="verify-swap-table"></a>

**Check the mount table** — Stop if verification fails.

```bash
# Check the edited mount table before changing the running VM.
sudo findmnt --verify --tab-file /etc/fstab
```

**Active swap only** — Before running `swapoff` for each active source, replace `<ACTUAL_SWAP_FILE_OR_DEVICE>` with the verified path on this VM. If no swap is active, skip to the final check.

```bash
# Disable only the selected swap area and check for others still active.
sudo swapoff '<ACTUAL_SWAP_FILE_OR_DEVICE>'
```

**Final check**

```bash
# Confirm that only the header remains after disabling swap.
cat /proc/swaps
```

**Expected result** — Only the header remains in `/proc/swaps`. If a check fails, use the recovery instructions below.

</details>

<a id="recovery-if-swap-configuration-fails"></a>

<details>
<summary>Recovery only · Swap configuration or verification failed</summary>

If `fstab` verification failed after an edit, restore only this attempt’s backup and verify it again. Stop if that backup is missing or belongs to another VM.

```bash
# Restore and validate the original mount table if the edit fails.
sudo cp -a "$BP_RUNTIME_DIR/fstab.before" /etc/fstab
sudo findmnt --verify --tab-file /etc/fstab
```

If you also disabled a previously active swap source, re-enable only that
source after restoring and verifying the original `fstab`.

```bash
# Restore the original swap area when rolling back the change.
sudo swapon '<ACTUAL_SWAP_FILE_OR_DEVICE>'
```

Investigate any memory pressure or mapping errors before trying again.

</details>

<a id="4-configure-containerd-221"></a>
<a id="configure-containerd-221"></a>

#### 3.1.4 Configure containerd 2.2.1

**Run on** — Each VM · sudo · same shell

Generate a local configuration on each VM. The [containerd 2.2.1 guide](https://github.com/containerd/containerd/blob/v2.2.1/docs/cri/config.md#cgroup-driver) identifies the runc table for version 3.

```bash
# Record the runtime versions and generate a fresh VM configuration once.
containerd --version
runc --version
(
  set -C
  containerd config default > "$BP_RUNTIME_DIR/containerd.reviewed.toml"
)
```

Open the generated file. On a retry, open the existing copy directly.

```bash
# Edit the local copy before changing the running service.
nano "$BP_RUNTIME_DIR/containerd.reviewed.toml"
```

In the existing table below, change only `SystemdCgroup` to `true` so runc and kubelet use the same cgroup driver.

```toml
[plugins.'io.containerd.cri.v1.runtime'.containerd.runtimes.runc.options]
SystemdCgroup = true
```

```bash
# Stop on an incompatible format, disabled plugins or a different cgroup driver.
python3 - "$BP_RUNTIME_DIR/containerd.reviewed.toml" <<'PY'
import sys, tomllib
from pathlib import Path

config = tomllib.loads(Path(sys.argv[1]).read_text())
if config.get('version') != 3:
    raise SystemExit('Expected containerd configuration version 3')
if config.get('disabled_plugins'):
    raise SystemExit('Review disabled plugins before continuing')
runtime = config['plugins']['io.containerd.cri.v1.runtime']
options = runtime['containerd']['runtimes']['runc']['options']
if options.get('SystemdCgroup') is not True:
    raise SystemExit('Set SystemdCgroup to true in the runc options')
print('PASS: version 3 and runc SystemdCgroup=true')
PY
```

<a id="review-the-existing-configuration"></a>

**On both VMs, including new installations** — Validate the file above and run the directory check below. Keep backups and diffs private. They may contain registry credentials.

```bash
# Stop if the directory is inaccessible or the configuration is a link.
test -d /etc/containerd || sudo install -d -m 0755 /etc/containerd
test -x /etc/containerd
test ! -L /etc/containerd/config.toml
if test -e /etc/containerd/config.toml
then
  printf '%s\n' 'Existing configuration. Complete the backup and review below.'
else
  printf '%s\n' 'No previous configuration. Continue to installation.'
fi
```

<details>
<summary>Existing configuration only · Back up and compare</summary>

```bash
# Preserve the original once. On a retry, confirm it still matches the live file.
backup="$BP_RUNTIME_DIR/containerd.before.toml"
test ! -L "$backup"
if test -e "$backup"
then
  sudo cmp "$backup" /etc/containerd/config.toml
else
  sudo cp -a /etc/containerd/config.toml "$backup"
fi
# A diff exit code of 1 means the files differ. Other errors stop the review.
sudo diff -u "$backup" "$BP_RUNTIME_DIR/containerd.reviewed.toml" > "$BP_RUNTIME_DIR/containerd.diff" || test "$?" -eq 1
less "$BP_RUNTIME_DIR/containerd.diff"
```

Preserve required site settings and repeat validation after any edit. If the live file has already changed, stop and compare it with the original backup and the reviewed copy.

</details>

**Installation** — Proceed only with a validated file and a completed review of any previous settings.

```bash
# Load the reviewed configuration and check both CRI plugins.
sudo install -m 0600 "$BP_RUNTIME_DIR/containerd.reviewed.toml" /etc/containerd/config.toml
sudo systemctl enable containerd.service
sudo systemctl restart containerd.service
# Check service and plugin status before installing Kubernetes.
sudo systemctl is-active containerd.service
sudo ctr plugins ls
```

**Expected result** — The service is active. Both CRI image and runtime plugins show `ok`. On error, preserve diagnostics and investigate before restarting or restoring a backup.

<a id="5-install-kubernetes-135-packages"></a>
<a id="install-kubernetes-135-packages"></a>

#### 3.1.5 Install Kubernetes 1.35 packages

**Run on** — Each VM · sudo · same shell

**Before writing** — Stop if a key or source already exists. Review it before continuing.

```bash
# Keep the download in this VM’s run directory and protect existing APT files.
sudo install -d -m 0755 /etc/apt/keyrings
test ! -e "$BP_RUNTIME_DIR/Release.key"
test ! -L "$BP_RUNTIME_DIR/Release.key"
test ! -e "$BP_RUNTIME_DIR/kubernetes-apt-keyring.gpg"
test ! -L "$BP_RUNTIME_DIR/kubernetes-apt-keyring.gpg"
sudo test ! -e /etc/apt/keyrings/kubernetes-apt-keyring.gpg
sudo test ! -L /etc/apt/keyrings/kubernetes-apt-keyring.gpg
sudo test ! -e /etc/apt/sources.list.d/kubernetes.list
sudo test ! -L /etc/apt/sources.list.d/kubernetes.list
curl -fLsS https://pkgs.k8s.io/core:/stable:/v1.35/deb/Release.key -o "$BP_RUNTIME_DIR/Release.key"
gpg --show-keys --with-fingerprint "$BP_RUNTIME_DIR/Release.key"
```

1. Check the expiration date on the **downloaded key**. The date on the project page can differ.
2. Compare its **full primary fingerprint** with the [Kubernetes project key on openSUSE Build Service](https://build.opensuse.org/projects/isv:kubernetes/signing_keys) and the tested fingerprint below.

`DE15 B144 86CD 377B 9E87  6E1A 2346 54DA 9A29 6436`

> [!WARNING]
> Stop if the key is expired, revoked or missing, if you see an unexpected additional key, or if the fingerprints differ. Confirm any key change with the repository maintainer before trusting a replacement.

Install only the verified key.

```bash
# Convert the approved key to the binary format used by APT.
gpg --dearmor --output "$BP_RUNTIME_DIR/kubernetes-apt-keyring.gpg" "$BP_RUNTIME_DIR/Release.key"
sudo install -m 0644 "$BP_RUNTIME_DIR/kubernetes-apt-keyring.gpg" \
  /etc/apt/keyrings/kubernetes-apt-keyring.gpg

# Restrict the Kubernetes repository to its own signing key.
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.35/deb/ /' |
  sudo tee /etc/apt/sources.list.d/kubernetes.list

sudo apt-get update
# Confirm that all four exact revisions below are available on this VM.
apt-cache policy kubeadm kubelet kubectl cri-tools
```

If a revision is missing, stop and record the gap.

```bash
# Install the selected versions and keep Kubernetes at this release.
sudo apt-get install --no-remove \
  kubeadm=1.35.9-1.1 kubelet=1.35.9-1.1 kubectl=1.35.9-1.1 cri-tools=1.35.0-1.1

sudo apt-mark hold kubeadm kubelet kubectl
# Compare installed versions with 3.1.1 and the four packages above.
dpkg-query -W containerd runc nfs-common kubeadm kubelet kubectl cri-tools

# Check the runtime socket that kubelet will use to start containers.
sudo crictl --runtime-endpoint unix:///run/containerd/containerd.sock info
```

**Expected result** — The installed revisions match. In `crictl info`, find each condition by `type` and read its `status`. `RuntimeReady` must be `true`. `NetworkReady` can still be `false` until Calico is installed.

Save the runtime checks from both VMs before continuing on `cp1`.

---

<a id="base-04-initialize-cp1-and-join-worker1"></a>
<a id="2-initialize-the-control-plane-and-install-calico--base-04"></a>

<a id="32-initialize-the-control-plane-and-install-calico--base-04"></a>

### 3.2. Initialize the control plane and install Calico

Complete step 3.1 on both VMs and match the reviewed kubeadm configuration to the deployment profile.

<a id="1-restore-the-working-environment"></a>
<a id="restore-the-working-environment"></a>

#### 3.2.1 Restore the shell after reconnecting

<details>
<summary>Only after a disconnect · Reopen the current attempt</summary>

**Run on** — Either VM · sudo · original package root

[Check sudo access](start-here.md#sudo-access) and confirm the run ID against your records.

```bash
# Reopen the original working directory without recreating it or its backups.
set -euo pipefail
umask 077
source ./private/run.env
BP_RUNTIME_DIR="$PWD/private/runtime-$BP_RUN"
test -d "$BP_RUNTIME_DIR"
test ! -L "$BP_RUNTIME_DIR"
ls -la "$BP_RUNTIME_DIR"
```

Compare the saved output and live state with the last completed check. Resume at the first unfinished task. Stop on any mismatch. Never repeat initialization or a join based on the directory contents alone.

</details>

<a id="2-initialize-the-control-plane-on-cp1"></a>
<a id="initialize-the-control-plane-on-cp1"></a>

#### 3.2.2 Initialize the control plane on cp1

**Run on** — `cp1` · sudo · package root with the reviewed profile

Check `artifacts/baseline/kubeadm-init.yaml` against the allocation. The advertised address, kubelet node IP and control plane endpoint must use `BP_API_IP`. The API port is `6443`.

```bash
# Compare the profile with the actual NIC2 address and the three YAML entries.
set -euo pipefail
source ./private/run.env
printf 'Expected API %s:6443\n' "$BP_API_IP"
ip -4 -br address
grep -E 'advertiseAddress:|bindPort:|value:|controlPlaneEndpoint:' artifacts/baseline/kubeadm-init.yaml
# Stop if there is evidence of an earlier initialization.
sudo test ! -e /etc/kubernetes/admin.conf
sudo test ! -e /etc/kubernetes/manifests/kube-apiserver.yaml
sudo test ! -e /var/lib/etcd/member
```

Continue only on a fresh control plane with matching addresses.

```bash
# Validate the control plane settings before downloading its images.
sudo kubeadm config validate --config artifacts/baseline/kubeadm-init.yaml

sudo kubeadm config images pull --kubernetes-version v1.35.9
```

> [!WARNING]
> Run this once on a new `cp1` control plane. If initialization stops partway through, diagnose the failure and agree on recovery before retrying.

```bash
# Initialize the control plane once without displaying the join token.
sudo kubeadm init --config artifacts/baseline/kubeadm-init.yaml --skip-token-print
```

`--skip-token-print` hides the initial bootstrap token. It still exists for 24 hours by default. Keep it separate from the two-hour worker token in 3.3.2. Do not print the token list.

```bash
# Confirm that the new API responds through the administrator configuration.
sudo test -s /etc/kubernetes/admin.conf
sudo kubectl --kubeconfig=/etc/kubernetes/admin.conf get nodes -o wide
```

**Expected result** — Only `k8s-cp1` is registered, with its assigned address. If it is not listed yet, repeat the read before continuing. `NotReady` is normal until networking starts.

<a id="3-install-calico-v3322"></a>
<a id="install-calico-v3322"></a>

#### 3.2.3 Install Calico v3.32.2

**Run on** — `cp1` · sudo · same package root

Run these blocks in order. Continue only after each check succeeds.

```bash
# Fetch the Calico definitions and operator needed for pod networking.
curl -fLsS https://raw.githubusercontent.com/projectcalico/calico/v3.32.2/manifests/v1_crd_projectcalico_org.yaml -o artifacts/baseline/v1_crd_projectcalico_org.yaml

curl -fLsS https://raw.githubusercontent.com/projectcalico/calico/v3.32.2/manifests/tigera-operator.yaml -o artifacts/baseline/tigera-operator.yaml
```

```bash
# Check both downloads from the directory containing the manifest files.
cd artifacts/baseline

sha256sum -c calico-downloads.sha256

cd ../..
```

If any checksum does not match, stop. Do not apply the downloaded manifests.

```bash
# Register Calico resource types and install the operator that manages them.
sudo kubectl --kubeconfig=/etc/kubernetes/admin.conf create -f artifacts/baseline/v1_crd_projectcalico_org.yaml -f artifacts/baseline/tigera-operator.yaml
```

```bash
# Wait until Kubernetes recognizes the new types and the operator can use them.
sudo kubectl --kubeconfig=/etc/kubernetes/admin.conf wait --for=condition=Established --timeout=120s crd/installations.operator.tigera.io crd/apiservers.operator.tigera.io

sudo kubectl --kubeconfig=/etc/kubernetes/admin.conf -n tigera-operator rollout status deployment/tigera-operator --timeout=180s
```

```bash
# Apply the reviewed Calico network and API server settings to this cluster.
sudo kubectl --kubeconfig=/etc/kubernetes/admin.conf apply -f artifacts/f5/observed/network/calico-v3.32.2/installation.yaml -f artifacts/f5/observed/network/calico-v3.32.2/apiserver.yaml
```

**Expected result** — The operator has rolled out, both CRDs are established and the installation and API server configurations were accepted. Check full network readiness after the worker joins.

---

<a id="4-configure-the-worker-node-address"></a>
<a id="3-prepare-and-join-worker1--base-04"></a>

<a id="33-prepare-and-join-worker1--base-04"></a>

### 3.3. Prepare and join worker1

#### 3.3.1 Set the worker address

**Run on** — `worker1` · sudo · package root with `BP_RUNTIME_DIR` from step 3.1

```bash
# Back up the worker settings so the previous node IP can be restored.
test -x /etc/default
test ! -L /etc/default/kubelet
if test -e /etc/default/kubelet
then
  test ! -e "$BP_RUNTIME_DIR/kubelet.before"
  sudo cp -a /etc/default/kubelet "$BP_RUNTIME_DIR/kubelet.before"
fi
```

```bash
# Set the worker's node IP so kubelet uses NIC2 for cluster traffic.
sudoedit /etc/default/kubelet
```

**File content** — Replace the existing `KUBELET_EXTRA_ARGS` line, even if it is empty. Add it only if absent. Use the worker address from your profile and preserve other required arguments. The example uses `10.203.0.11`.

```text
KUBELET_EXTRA_ARGS="--node-ip=10.203.0.11"
```

Save and close the file. The join in 3.3.4 reloads systemd and restarts kubelet.

<a id="5-generate-a-temporary-join-command-on-cp1"></a>
<a id="generate-a-temporary-join-command-on-cp1"></a>

#### 3.3.2 Generate a temporary join command on cp1

**Run on** — `cp1` · sudo · package root

Create one two-hour token for `worker1`. BF3 gets its own token in [step 5.2](onboarding.md#create-the-join-token). Keep this shell open through revocation.

> [!WARNING]
> Keep tracing off. Never display the join file or copy its contents into a shared log.

```bash
# Create one private file without replacing an earlier join command.
set -euo pipefail
source ./private/run.env
umask 077
BP_JOIN_NAME="worker1-join-$BP_RUN.sh"
BP_JOIN_FILE="$PWD/private/$BP_JOIN_NAME"
test ! -e "$BP_JOIN_FILE"
test ! -L "$BP_JOIN_FILE"
(
  set -C
  sudo kubeadm token create --ttl 2h --print-join-command > "$BP_JOIN_FILE"
)
test -s "$BP_JOIN_FILE"
chmod 600 "$BP_JOIN_FILE"
```

**Verify on cp1** — Check the API address and [CA public key hash](onboarding.md#521-calculate-the-ca-public-key-hash) before transfer. Use the local CA certificate as the trusted source.

```bash
# Derive the trusted CA hash independently of the join file.
ca_hash=$(
  sudo openssl x509 -in /etc/kubernetes/pki/ca.crt -pubkey -noout |
    openssl pkey -pubin -outform DER |
    sha256sum | awk '{print $1}'
)

# Accept one worker command for this API and CA. Keep the token private.
python3 -I - "$BP_JOIN_FILE" "$BP_API_IP:6443" "sha256:$ca_hash" <<'PY'
import hashlib, re, sys
from pathlib import Path

path, endpoint, ca = sys.argv[1:]
data = Path(path).read_bytes()
args = data.split()
if len(args) != 7 or args[:4] != [b'kubeadm', b'join', endpoint.encode(), b'--token']:
    raise SystemExit('Unexpected join command or API address')
if not re.fullmatch(rb'[a-z0-9]{6}\.[a-z0-9]{16}', args[4]):
    raise SystemExit('Invalid worker token format')
if args[5:] != [b'--discovery-token-ca-cert-hash', ca.encode()]:
    raise SystemExit('Cluster CA mismatch')
print('Verified', endpoint, ca)
print('File SHA-256', hashlib.sha256(data).hexdigest())
PY
```

**Expected result** — `Verified` with the API endpoint and CA hash, then `File SHA-256`. Keep the **file** digest for the next step.

**If creation or verification fails** — Stop. Preserve the file and determine whether a token was issued. Revoke only a positively identified worker token in 3.3.5 before retrying.

#### 3.3.3 Transfer the private file and compare both copies

<a id="transfer-worker-join"></a>

**Both routes** — Use the 64 hexadecimal digits from `File SHA-256` in 3.3.2. If missing, repeat only the verification block on `cp1`. The CA hash identifies the cluster.

Choose one [verified route](start-here.md#check-access-paths). The examples assume `~/blueprint` on both VMs and `private/` mode `0700`. For a [management relay](#worker-join-relay), skip the direct transfer.

**Run on** — `cp1` · direct SSH only · original shell with the verified worker alias

```bash
# Send only this file, and stop if a worker copy already exists.
ssh -n -o StrictHostKeyChecking=yes bp-worker1 "test ! -e blueprint/private/$BP_JOIN_NAME && test ! -L blueprint/private/$BP_JOIN_NAME"
scp -o StrictHostKeyChecking=yes "private/$BP_JOIN_NAME" "bp-worker1:blueprint/private/$BP_JOIN_NAME"
```

<a id="worker-join-relay"></a>

<details>
<summary>Relay only · Copy via the authorized management machine</summary>

**Run on** — Authorized workstation or management host · operator · package root with this run’s profile and verified SSH aliases

Replace `<CP1_FILE_SHA256>` with the file digest from `cp1`.

```bash
# Receive an owner-only copy and compare it with cp1 before forwarding it.
set -euo pipefail
source ./private/run.env
umask 077
BP_JOIN_NAME="worker1-join-$BP_RUN.sh"
digest='<CP1_FILE_SHA256>'
[[ "$digest" =~ ^[0-9a-f]{64}$ ]]
test ! -e "private/$BP_JOIN_NAME"
test ! -L "private/$BP_JOIN_NAME"
scp -o StrictHostKeyChecking=yes "bp-cp1:blueprint/private/$BP_JOIN_NAME" "private/$BP_JOIN_NAME"
chmod 600 "private/$BP_JOIN_NAME"
printf '%s  %s\n' "$digest" "private/$BP_JOIN_NAME" | sha256sum -c -
ssh -n -o StrictHostKeyChecking=yes bp-worker1 "test ! -e blueprint/private/$BP_JOIN_NAME && test ! -L blueprint/private/$BP_JOIN_NAME"
scp -o StrictHostKeyChecking=yes "private/$BP_JOIN_NAME" "bp-worker1:blueprint/private/$BP_JOIN_NAME"
```

Keep the relay shell open. Remove this temporary copy after `worker1` confirms the digest below.

</details>

**Run on** — `worker1` · operator · package root · both routes

Replace `<CP1_FILE_SHA256>` with the digest obtained directly from `cp1`.

```bash
# Check the run, file and trusted digest before using the worker copy.
set -euo pipefail
source ./private/run.env
BP_JOIN_FILE="$PWD/private/worker1-join-$BP_RUN.sh"
digest='<CP1_FILE_SHA256>'
[[ "$digest" =~ ^[0-9a-f]{64}$ ]]
test ! -L "$BP_JOIN_FILE"
test -f "$BP_JOIN_FILE"
test -s "$BP_JOIN_FILE"
chmod 600 "$BP_JOIN_FILE"
printf '%s  %s\n' "$digest" "$BP_JOIN_FILE" | sha256sum -c -
```

**Expected result** — `OK` on `worker1` and on the relay if used. Stop on any difference. Keep the worker shell open.

**Relay only** — Once the worker reports `OK`, run `rm -- "private/$BP_JOIN_NAME"` in the original management shell.

<a id="6-join-worker1-to-the-cluster"></a>
<a id="join-worker1-to-the-cluster"></a>

#### 3.3.4 Join worker1 to the cluster

**Run on** — `worker1` · sudo · same shell

If disconnected before joining, repeat the worker copy check first.

```bash
# Recheck the exact bytes being used and pass arguments directly to kubeadm.
sudo python3 -I - "$BP_JOIN_FILE" "$digest" "$BP_API_IP:6443" <<'PY'
import hashlib, os, sys
from pathlib import Path

path, expected, endpoint = sys.argv[1:]
data = Path(path).read_bytes()
if hashlib.sha256(data).hexdigest() != expected:
    raise SystemExit('Join file changed')
args = data.split()
if len(args) != 7 or args[:3] != [b'kubeadm', b'join', endpoint.encode()]:
    raise SystemExit('Check worker profile and API endpoint')
if args[3] != b'--token' or args[5] != b'--discovery-token-ca-cert-hash':
    raise SystemExit('Unexpected join options')
os.execvp('kubeadm', args)
PY
```

**Expected result** — `k8s-worker1` joins. Revoke the identified token on `cp1` even if the join fails.

**On failure** — After revocation, stop. Investigate partial membership, ambiguous CRI sockets or a wrong node name before any retry.

<a id="7-verify-both-nodes"></a>
<a id="verify-both-nodes"></a>

#### 3.3.5 Revoke the worker token and remove the private files

**Run on** — `cp1` · sudo · original shell · package root

After a disconnect, [restore this attempt](#321-restore-the-shell-after-reconnecting) on `cp1`. Use the original private file. If it is missing or uncertain, stop and reconcile the issued token with the cluster operator.

```bash
# Extract only the public ID from the original command and revoke that token.
BP_JOIN_FILE="$PWD/private/worker1-join-$BP_RUN.sh"
test -s "$BP_JOIN_FILE"
test ! -L "$BP_JOIN_FILE"
BP_TOKEN_ID=$(python3 -I - "$BP_JOIN_FILE" <<'PY'
import re, sys
from pathlib import Path

args = Path(sys.argv[1]).read_bytes().split()
if len(args) != 7 or args[:2] != [b'kubeadm', b'join'] or args[3] != b'--token':
    raise SystemExit('Unexpected join command')
if not re.fullmatch(rb'[a-z0-9]{6}\.[a-z0-9]{16}', args[4]):
    raise SystemExit('Cannot identify the worker token')
print(args[4].split(b'.')[0].decode())
PY
)
sudo kubeadm token delete "$BP_TOKEN_ID"
```

Record the public ID and successful revocation. If revocation failed, stop and resolve it on `cp1`. Remove only this attempt’s copies from the machines that received them.

**Run on** — `cp1` and `worker1` · original operator · package root with this run’s profile

```bash
# Remove the local copy of the join command once it is no longer needed.
rm -- "private/worker1-join-$BP_RUN.sh"
```

#### 3.3.6 Wait for the two nodes

<a id="vm-restart-check"></a>

<details>
<summary>Restarted VM pair only · Verify the current boots</summary>

SSH can return before the API. Kubernetes may still show the previous boot’s node and network status.

**Run on** — Both VMs · package root

Repeat the [route checks](baseline.md#guest-route-check). Keep each boot ID with its hostname.

```bash
# Record this VM's current boot ID to compare with the Kubernetes node.
hostname -s
cat /proc/sys/kernel/random/boot_id
```

**Run on** — `cp1` · sudo · package root

Replace both boot IDs below. The API check retries up to 31 times. Stop on an authentication or certificate error.

```bash
# Wait for the API before using kubectl wait. SSH can return first.
set -euo pipefail
k=(sudo -n kubectl --kubeconfig=/etc/kubernetes/admin.conf)
for attempt in {1..31}
do
  if reply=$("${k[@]}" --request-timeout=5s get --raw=/readyz 2>&1)
  then
    printf '%s\n' "$reply"
    break
  fi
  # Retry temporary startup errors only. Stop on unknown or access errors.
  printf '%s\n' "$reply" >&2
  if ! grep -Eq 'was refused|connection refused|i/o timeout|ServiceUnavailable|readyz check failed' <<<"$reply"
  then
    false
  fi
  if (( attempt == 31 ))
  then
    echo 'API not ready. Check the control plane before continuing.' >&2
    false
  fi
  sleep 5
done
# Reject Ready conditions left over from an earlier boot.
cp1_boot='<CP1_BOOT_ID>'
worker_boot='<WORKER1_BOOT_ID>'
"${k[@]}" wait --timeout=180s --for="jsonpath={.status.nodeInfo.bootID}=$cp1_boot" node/k8s-cp1
"${k[@]}" wait --timeout=180s --for="jsonpath={.status.nodeInfo.bootID}=$worker_boot" node/k8s-worker1
# Wait for live networking and DNS before sending requests.
"${k[@]}" -n calico-system rollout status daemonset/calico-node --timeout=180s
"${k[@]}" -n calico-system wait --for=condition=Ready --timeout=180s pod -l k8s-app=calico-node
"${k[@]}" -n calico-system get pods -l k8s-app=calico-node -o wide
"${k[@]}" -n kube-system rollout status deployment/coredns --timeout=180s
```

**Expected result** — Kubernetes reports both current boot IDs. One Calico pod is Ready on each VM and CoreDNS is available. Continue with the two-node check below. Stop on a timeout or mismatch.

</details>

<a id="wait-for-both-nodes"></a>

**Run on** — `cp1` · sudo · verified package root

```bash
# Wait for both nodes to become usable before testing cluster networking.
sudo kubectl --kubeconfig=/etc/kubernetes/admin.conf wait --for=condition=Ready --timeout=300s node/k8s-cp1 node/k8s-worker1
```

<a id="check-the-two-node-names-and-labels"></a>

#### 3.3.7 Check the two node names and labels

**Run on** — `cp1` · sudo · package root

```bash
# Check node names, addresses and hostname labels used for workload placement.
sudo kubectl --kubeconfig=/etc/kubernetes/admin.conf get nodes -o wide -L kubernetes.io/hostname
```

**Before checking Calico** — Require exactly `k8s-cp1` and `k8s-worker1`. Both must be `Ready`, with the assigned `INTERNAL-IP` and `HOSTNAME` equal to `NAME`. Stop on a mismatch.

**Wait for Calico** — Nodes can report `Ready` while the network components are still starting. Check all rows together. Allow up to 37 reads, five seconds apart. Each request has a ten-second timeout.

```bash
# Require all four components in this profile and reject any unhealthy row.
set -euo pipefail
for attempt in {1..37}
do
  status=$(sudo kubectl --kubeconfig=/etc/kubernetes/admin.conf --request-timeout=10s get tigerastatus)
  printf '%s\n' "$status"
  if awk '
    NR == 1 && ($2 != "AVAILABLE" || $3 != "PROGRESSING" || $4 != "DEGRADED") { bad = 1 }
    NR > 1 {
      seen[$1] = 1
      if ($2 != "True" || $3 != "False" || $4 != "False") bad = 1
    }
    END {
      exit (bad || !seen["apiserver"] || !seen["calico"] || !seen["ippools"] || !seen["tiers"])
    }' <<< "$status"
  then
    break
  fi
  if (( attempt == 37 ))
  then
    printf '%s\n' 'Calico did not become ready. Stop before the network tests.' >&2
    false
  fi
  sleep 5
done
```

**Expected result** — All four rows (`apiserver`, `calico`, `ippools`, `tiers`) are present. Every row shows `True`, `False`, `False` under `AVAILABLE`, `PROGRESSING` and `DEGRADED`. Stop on a failed query or timeout.

> [!NOTE]
> **From the step 4 checkpoint** — [Return to 4.4.2](baseline-bf3.md#442-pre-activation-checkpoint) after confirming both nodes and Calico. In step 3, continue to 3.4.

---

<a id="verify-the-two-node-cluster-network"></a>
<a id="8-verify-cluster-networking"></a>
<a id="4-verify-cluster-networking--base-04"></a>

<a id="34-verify-cluster-networking--base-04"></a>

### 3.4. Verify cluster networking

Start after the nodes and Calico pass 3.3.7. Obtain permission for a temporary namespace. Finish all nine checks and cleanup before BF3 joins.

The manifest pins agnhost 2.66.1. Stop if the pull fails or either Pod lacks `curl` or `dig`.

<a id="create-the-temporary-resources"></a>

#### 3.4.1 Create the temporary resources

**Run on** — `cp1` · sudo · adapted package root with Bash, kubectl and GNU timeout

Keep both `nodeSelector` values fixed at `k8s-cp1` and `k8s-worker1`. Retain the control-plane taint. Only the cp1 test pod has the required toleration.

[Check sudo access](start-here.md#sudo-access). If `bp-baseline-check` exists, stop. Never adopt another run’s namespace.

```bash
# Allocate a unique private directory for this set of probes, including retries.
set -euo pipefail
source ./private/run.env
umask 077
mkdir -p private/runs
BP_BASE_EVIDENCE=$(mktemp -d "$PWD/private/runs/$BP_RUN-baseline.XXXXXXXX")
printf 'Keep this directory name for cleanup: %s\n' "$(basename "$BP_BASE_EVIDENCE")"
```

Save the printed directory name with your results **before** creating any resources. After a disconnect, resume only [cleanup](#343-remove-only-this-attempts-resources).

```bash
# Prevent overwrites and use a consistent locale for comparisons.
set -C
export LC_ALL=C
# Isolate the probes in a namespace labelled with this run's ID.
BP_KUBE=(sudo -n kubectl --kubeconfig=/etc/kubernetes/admin.conf -n bp-baseline-check)
sudo -n kubectl --kubeconfig=/etc/kubernetes/admin.conf create namespace bp-baseline-check
sudo -n kubectl --kubeconfig=/etc/kubernetes/admin.conf label namespace bp-baseline-check "blueprint-run=$BP_RUN"
# Save the namespace UID to detect replacement before cleanup.
BP_BASE_NAMESPACE_UID=$(sudo -n kubectl --kubeconfig=/etc/kubernetes/admin.conf get namespace bp-baseline-check -o jsonpath='{.metadata.uid}')
test -n "$BP_BASE_NAMESPACE_UID"
printf '%s\n' "$BP_BASE_NAMESPACE_UID" > "$BP_BASE_EVIDENCE/namespace.uid"
```

Continue in this shell. If creation stops before the UID is saved, preserve the attempt and investigate ownership before cleanup.

```bash
# Wait for a Ready probe on each node before testing connectivity.
"${BP_KUBE[@]}" create -f artifacts/baseline/connectivity-test.yaml
"${BP_KUBE[@]}" wait --for=condition=Ready --timeout=180s pod/probe-cp1 pod/probe-worker1
# Check probe placement and the Service addresses used in the test.
"${BP_KUBE[@]}" get pods -o wide
"${BP_KUBE[@]}" get services
# Confirm both probes have the HTTP and DNS tools before testing connectivity.
"${BP_KUBE[@]}" exec probe-cp1 -- curl --version
"${BP_KUBE[@]}" exec probe-worker1 -- curl --version
"${BP_KUBE[@]}" exec probe-cp1 -- dig -v
"${BP_KUBE[@]}" exec probe-worker1 -- dig -v
```

Stay in this shell. Capture both Pods, both Services and the `cp1` boot ID for comparison after the tests.

```bash
# Capture the boot and resource identities to detect changes during the test.
date -u
cat /proc/sys/kernel/random/boot_id > "$BP_BASE_EVIDENCE/boot.before"
timeout 30s "${BP_KUBE[@]}" get pod/probe-cp1 pod/probe-worker1 \
  service/probe-cp1 service/probe-worker1 -o json > "$BP_BASE_EVIDENCE/inventory.before.json"
# Use the live Pod and Service addresses as the expected destinations.
BP_CP1_POD_IP=$("${BP_KUBE[@]}" get pod probe-cp1 -o jsonpath='{.status.podIP}')
BP_WORKER_POD_IP=$("${BP_KUBE[@]}" get pod probe-worker1 -o jsonpath='{.status.podIP}')
BP_CP1_SERVICE_IP=$("${BP_KUBE[@]}" get service probe-cp1 -o jsonpath='{.spec.clusterIP}')
BP_WORKER_SERVICE_IP=$("${BP_KUBE[@]}" get service probe-worker1 -o jsonpath='{.spec.clusterIP}')
printf '%s\n' "$BP_CP1_POD_IP" "$BP_WORKER_POD_IP" "$BP_CP1_SERVICE_IP" "$BP_WORKER_SERVICE_IP"
```

Verify both Pods are Ready on `BP_CP1_NODE` and `BP_WORKER_NODE`
respectively. Match the four IPv4 addresses to the corresponding Pod and
Service records. Stop on a missing or unexpected address.

<a id="run-http-and-dns-probes"></a>

#### 3.4.2 Run HTTP and DNS probes

**Run on** — `cp1` · same shell

Each request runs inside the named Pod. The response files and `probes.log` provide the [per-check evidence](reference-run.md#evidence-for-formal-tests).

```bash
# Record the command, UTC interval and exit code separately from the response.
timed_probe() {
  local rc=0
  printf '%s start %s\n' "$(date -u -Ins)" "$*" >> "$BP_BASE_EVIDENCE/probes.log"
  timeout 20s "$@" || rc=$?
  printf '%s end rc=%s\n' "$(date -u -Ins)" "$rc" >> "$BP_BASE_EVIDENCE/probes.log"
  return "$rc"
}
```

**Checks 1–4** — Each Pod contacts its peer first by Pod IP, then by Service IP.

```bash
# Bound each request and record its status so a timeout is visible.
BP_CURL=(curl --disable --silent --show-error --noproxy '*' --fail
  --connect-timeout 3 --max-time 5 --write-out '\nHTTP_STATUS=%{http_code}\n')
# Test direct Pod routing in both directions without relying on DNS.
timed_probe "${BP_KUBE[@]}" exec probe-cp1 -- "${BP_CURL[@]}" \
  "http://$BP_WORKER_POD_IP:8080/hostname" > "$BP_BASE_EVIDENCE/cp1-peer.txt"
timed_probe "${BP_KUBE[@]}" exec probe-worker1 -- "${BP_CURL[@]}" \
  "http://$BP_CP1_POD_IP:8080/hostname" > "$BP_BASE_EVIDENCE/worker1-peer.txt"
# Repeat through Service IPs to check Kubernetes forwarding.
timed_probe "${BP_KUBE[@]}" exec probe-cp1 -- "${BP_CURL[@]}" \
  "http://$BP_WORKER_SERVICE_IP:8080/hostname" > "$BP_BASE_EVIDENCE/cp1-service.txt"
timed_probe "${BP_KUBE[@]}" exec probe-worker1 -- "${BP_CURL[@]}" \
  "http://$BP_CP1_SERVICE_IP:8080/hostname" > "$BP_BASE_EVIDENCE/worker1-service.txt"
```

**Checks 5–9** — Resolve both Service names, send one HTTP echo request in
each direction using those names, then query a name that must be absent.

```bash
# Resolve each peer's Service name and compare it with its live cluster IP.
timed_probe "${BP_KUBE[@]}" exec probe-cp1 -- dig +time=3 +tries=1 +short A \
  probe-worker1.bp-baseline-check.svc.cluster.local > "$BP_BASE_EVIDENCE/cp1-dns.txt"
timed_probe "${BP_KUBE[@]}" exec probe-worker1 -- dig +time=3 +tries=1 +short A \
  probe-cp1.bp-baseline-check.svc.cluster.local > "$BP_BASE_EVIDENCE/worker1-dns.txt"
# Send a known message by name to check DNS and HTTP together.
timed_probe "${BP_KUBE[@]}" exec probe-cp1 -- "${BP_CURL[@]}" \
  'http://probe-worker1.bp-baseline-check.svc.cluster.local:8080/echo?msg=bp-baseline-echo' \
  > "$BP_BASE_EVIDENCE/cp1-echo.txt"
timed_probe "${BP_KUBE[@]}" exec probe-worker1 -- "${BP_CURL[@]}" \
  'http://probe-cp1.bp-baseline-check.svc.cluster.local:8080/echo?msg=bp-baseline-echo' \
  > "$BP_BASE_EVIDENCE/worker1-echo.txt"
# Query a missing Service to verify that DNS reports NXDOMAIN.
timed_probe "${BP_KUBE[@]}" exec probe-cp1 -- dig +time=3 +tries=1 +noall +comments A \
  absent-probe.bp-baseline-check.svc.cluster.local > "$BP_BASE_EVIDENCE/negative-dns.txt"
```

Capture the final inventory and display the nine results with filenames.

```bash
# Capture the final inventory and reject a cp1 reboot during the probes.
timeout 30s "${BP_KUBE[@]}" get pod/probe-cp1 pod/probe-worker1 \
  service/probe-cp1 service/probe-worker1 -o json > "$BP_BASE_EVIDENCE/inventory.after.json"
cat /proc/sys/kernel/random/boot_id > "$BP_BASE_EVIDENCE/boot.after"
cmp "$BP_BASE_EVIDENCE/boot.before" "$BP_BASE_EVIDENCE/boot.after"
# Show the response files together so all nine checks can be reviewed.
date -u
cat "$BP_BASE_EVIDENCE/probes.log"
grep -H '^' "$BP_BASE_EVIDENCE"/*.txt
```

Compare the inventories by kind and name. Require unchanged UIDs, node
placement, Pod IPs and ClusterIPs, and both Pods still Ready. Require
exit code 0 for each command and `HTTP_STATUS=200` for every HTTP response.

**Expected result** — Match each file to the expected response below. The column identifies the sending Pod.

| Check | From `probe-cp1` | From `probe-worker1` |
| --- | --- | --- |
| 1–2. Peer Pod IP | `cp1-peer.txt` → `probe-worker1` | `worker1-peer.txt` → `probe-cp1` |
| 3–4. Peer ClusterIP | `cp1-service.txt` → `probe-worker1` | `worker1-service.txt` → `probe-cp1` |
| 5–6. DNS A record | `cp1-dns.txt` → only `BP_WORKER_SERVICE_IP` | `worker1-dns.txt` → only `BP_CP1_SERVICE_IP` |
| 7–8. HTTP via DNS | `cp1-echo.txt` → `bp-baseline-echo` | `worker1-echo.txt` → `bp-baseline-echo` |
| 9. Missing DNS name | `negative-dns.txt` → `status: NXDOMAIN` | No second request |

Record each verdict with its times and return code. Reject missing results, changed identities, timeouts, SERVFAIL or a wrong response.

> [!IMPORTANT]
> **If a probe fails**, preserve the output and inspect the namespace and Calico before cleanup. On `cp1`, read `sudo -n kubectl --kubeconfig=/etc/kubernetes/admin.conf -n bp-baseline-check get pods,services,endpointslices -o wide` and `sudo -n kubectl --kubeconfig=/etc/kubernetes/admin.conf get tigerastatus`. Record the failure and proposed correction before changing networking.

<a id="remove-only-this-attempts-resources"></a>

#### 3.4.3 Remove only this attempt's resources

**Run on** — `cp1` · sudo · same package root and evidence directory

Keep the original directory and UID file. Stop if either is missing. Never replace the saved UID with a live value.

<details>
<summary>After a disconnect only · Recover the original probe directory</summary>

Return to the same `cp1` package root and [check sudo access](start-here.md#sudo-access). Replace `<SAVED_DIRECTORY_NAME>` with the name recorded in 3.4.1, including the random suffix.

```bash
# Require the recorded directory for this run, even if several attempts exist.
set -euo pipefail
source ./private/run.env
umask 077
saved='<SAVED_DIRECTORY_NAME>'
[[ "$saved" == "$BP_RUN-baseline."* && "$saved" != */* ]]
BP_BASE_EVIDENCE="$PWD/private/runs/$saved"
test -d "$BP_BASE_EVIDENCE"
test ! -L "$BP_BASE_EVIDENCE"
# Limit subsequent queries to the probe namespace.
export LC_ALL=C
BP_KUBE=(sudo -n kubectl --kubeconfig=/etc/kubernetes/admin.conf -n bp-baseline-check)
```

</details>

**All paths** — Verify ownership before listing resources and again before each deletion.

```bash
# Reject a replacement namespace or a different run label.
read -r BP_BASE_NAMESPACE_UID < "$BP_BASE_EVIDENCE/namespace.uid"
test -n "$BP_BASE_NAMESPACE_UID"
check_probe_namespace() {
  local query=(sudo -n kubectl --kubeconfig=/etc/kubernetes/admin.conf get namespace bp-baseline-check)
  test "$("${query[@]}" -o jsonpath='{.metadata.labels.blueprint-run}')" = "$BP_RUN"
  test "$("${query[@]}" -o jsonpath='{.metadata.uid}')" = "$BP_BASE_NAMESPACE_UID"
}
check_probe_namespace
# List all visible resource types to spot unrelated objects before deletion.
BP_RESOURCE_KINDS=$(sudo -n kubectl --kubeconfig=/etc/kubernetes/admin.conf api-resources --verbs=list --namespaced -o name)
test -n "$BP_RESOURCE_KINDS"
while IFS= read -r kind
do
  "${BP_KUBE[@]}" get "$kind" -o name
done <<< "$BP_RESOURCE_KINDS"
```

Expect only the two test Pods and Services, their Endpoints, EndpointSlices and Events, the default ServiceAccount and `kube-root-ca.crt` ConfigMap. Keep the namespace reserved until cleanup finishes.

**Stop** on a failed listing, an unknown object or another user. Identify the owner before proceeding.

```bash
# Check the run and UID immediately before each removal.
check_probe_namespace
"${BP_KUBE[@]}" delete -f artifacts/baseline/connectivity-test.yaml --wait=true --timeout=120s
check_probe_namespace
sudo -n kubectl --kubeconfig=/etc/kubernetes/admin.conf delete namespace bp-baseline-check --wait=true --timeout=120s
# Confirm the test namespace is gone.
sudo -n kubectl --kubeconfig=/etc/kubernetes/admin.conf get namespaces -o name
```

**Expected result** — Both delete commands return zero and `bp-baseline-check` must
be absent from the namespace list. Record the cleanup result. If deletion
times out, preserve the result and inspect finalizers with the operator.
Do not force removal. A later attempt uses a new evidence directory and
requires the preceding namespace to be absent.

---

<a id="two-node-kubernetes-cluster-ready"></a>

## Verify

- [ ] Both nodes are `Ready` with the expected IPs and labels. The runtimes and Calico passed their checks.
- [ ] All nine network tests passed. The test namespace is gone.
- [ ] The worker token was revoked and its private copies removed.

---

[↑ Top](#3-build-kubernetes) · [Overview](README.md) · [All steps](README.md#prepare-the-environment) · [References](README.md#references) · [← Previous](baseline.md) · [Next → 4. Prepare BlueField](baseline-bf3.md)
