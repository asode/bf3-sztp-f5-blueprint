# 6. Install cluster dependencies

**Step 6 of 9** · [Overview](README.md) · [All steps](README.md#prepare-the-environment) · [References](README.md#references) · [← Previous](onboarding.md) · [Next →](f5-deployment.md)

Install the networking, storage and certificate services that F5 needs. Confirm that Kubernetes can schedule both BF3 Scalable Functions (SFs).

<a id="prerequisites"></a>

## Before you begin

- [Step 5](onboarding.md#verify) passed for this run, including DHCP discovery, [script completion](onboarding.md#556-verify-post-completion-and-cleanup--sztp-01) and [the handoff](onboarding.md#56-verify-cluster-membership-and-the-handoff--handoff-01). Stop on failed cleanup or a pending Xverse acknowledgement.
- Have the [cluster dependencies](bom.md#kubernetes-and-networking) and [F5 components](bom.md#f5-big-ip-next-for-kubernetes) available. Confirm [registry access and license coverage](bom.md#licensing-and-access) for the remaining test window.

<a id="procedure"></a>

## In this step

| Start here | Where you work | What you finish |
| --- | --- | --- |
| [6.1 · Inputs and Helm](#61-verify-inputs-prepare-helm-and-install-gateway-api-definitions--cluster-01) | `cp1` → certificate holders → `cp1` | Verify inputs, lock the two SFs and install the Gateway API definitions. |
| [6.2 · Cluster services](#62-install-networking-storage-and-cert-manager--cluster-02) | `cp1` | Install networking, storage and the CA. Check BF3 for the first time. |
| [6.3 · Registry and certificates](#63-configure-registry-access-and-certificates--cluster-03) | MyF5 → `cp1` | Prepare image pulls and network attachments. Recheck BF3. |

[Node checks](#624-check-the-live-bf3-node) · [Verify](#verify)

> [!NOTE]
> From step 9, use only the [live node fields](#live-node-fields) and the [read-only F5 checks](f5-deployment.md#service-snapshot). Keep the step 9 shell and deadline.

---

<a id="cluster-01-inventory-and-inputs"></a>
<a id="cluster-01-prepare-the-environment-and-acquire-dependencies"></a>

<a id="1-check-inputs-and-acquire-dependencies--cluster-01"></a>

<a id="1-verify-inputs-prepare-helm-and-install-gateway-api-definitions--cluster-01"></a>

<a id="61-verify-inputs-prepare-helm-and-install-gateway-api-definitions--cluster-01"></a>

### 6.1. Verify inputs, prepare Helm and install Gateway API definitions

**Start in the package root on `cp1`.** The first block loads the profile and changes to `artifacts/f5`. Keep this shell open.

| Path in the following commands | Location relative to the package root |
| --- | --- |
| `../../private/run.env` | `private/run.env` holds the machine profile. |
| `private/` | `artifacts/f5/private/` holds private inputs and credentials. |
| `artifacts/` | `artifacts/f5/artifacts/` holds downloaded charts and manifests. |

[Install Helm](#614-install-or-verify-helm-on-cp1) only if it is missing. The [first cluster change](#apply-gateway-api)
installs Gateway API custom resource definitions (CRDs).

<a id="11-verify-prerequisites"></a>

#### 6.1.1 Verify prerequisites

**Run on** — `cp1` · sudo · protected package root

1. Check the host, VMs, NFS, DHCP reservation and network against the profile.
2. Confirm the trust anchors, [node names and labels](start-here.md#required-kubernetes-node-names), NFS paths and addresses.
3. On `cp1`, [check sudo access](start-here.md#sudo-access) and confirm that `/etc/kubernetes/admin.conf` selects this cluster.

```bash
# Load this run's settings and check the tools needed to prepare F5 files.
set -euo pipefail
source ./private/run.env
cd artifacts/f5
command -v python3
command -v make
command -v patch
# Keep downloaded charts separate from private configuration and credentials.
umask 077
mkdir -p artifacts private
chmod 700 private
```

**Expected result** — You are in `artifacts/f5` on `cp1`. The three tools are available and the local working directories are private.

<a id="12-define-the-provisioning-window"></a>

#### 6.1.2 Define the provisioning window

**Run on** — `cp1` · same Bash session · `artifacts/f5`

Record the planned UTC end of the test. Set `BP_WINDOW_SECONDS` to the number of seconds remaining until that time, including contingency time.

```bash
# Set the remaining test window so every certificate covers the same end time.
BP_WINDOW_SECONDS='<SECONDS_THROUGH_PLANNED_END>'
test "$BP_WINDOW_SECONDS" -gt 0
export BP_WINDOW_SECONDS
```

If you reconnect or start a new shell, recalculate and export this value before continuing.

<a id="13-validate-the-supplied-certificates"></a>

#### 6.1.3 Validate the supplied certificates

**Run on** — Each machine holding a certificate · authorized reader · directory with the certificate

Check each device or CA certificate. In each shell, set and export `BP_WINDOW_SECONDS` as described in [6.1.2](#612-define-the-provisioning-window), using the same planned UTC end time.

Replace `<CERTIFICATE_PEM>` with the actual certificate path.

```bash
# Check the certificate identity and fingerprint against the approved delivery.
openssl x509 -in '<CERTIFICATE_PEM>' -noout -subject -issuer -dates -fingerprint -sha256

# Reject certificates that will expire before the planned finish.
openssl x509 -in '<CERTIFICATE_PEM>' -noout -checkend "$BP_WINDOW_SECONDS"
```

**Expected result** — The certificate covers the full window. Stop if the validity check returns anything other than exit code `0`.

Also verify the certificate chain, intended usage and hostname against the trust settings in step 4.5. A successful `-checkend` check only establishes that the certificate will not expire within the specified window. It does not authenticate the certificate.

<a id="install-helm-on-cp1"></a>

#### 6.1.4 Install or verify Helm on cp1

**Run on** — `cp1` · sudo · original `artifacts/f5` shell

**Helm already installed?** [Skip to verification](#verify-helm). Resolve any version or path mismatch before proceeding. Never overwrite an existing binary.

**Only if Helm is missing** — For Linux amd64, verify the reference hashes below against your approved distribution before installing. Other architectures require a separately verified build and profile.

```bash
# Require an x86-64 host and an unused install path before installing Helm.
(
  set -euo pipefail
  test "$(uname -m)" = x86_64
  test ! -e /usr/local/bin/helm
  test ! -L /usr/local/bin/helm
  # Download the selected archive into a fresh directory and verify its checksum.
  mkdir private/helm-4.2.4
  cd private/helm-4.2.4
  f=helm-v4.2.4-linux-amd64.tar.gz
  curl -fsSL --max-time 120 -o "$f" "https://get.helm.sh/$f"
  printf '%s  %s\n' c306b46f719b0a4da32d0f78ee21bf90ce8d602f15b22ab753f0674d1670a7f3 "$f" | sha256sum -c -
  # Verify the extracted binary separately before installing it system-wide.
  tar -xzf "$f" linux-amd64/helm
  printf '%s\n' '92e191314f44aac173711bb0247c38c727f3ddf65ad16a01c0861d509a63a9e1  linux-amd64/helm' | sha256sum -c -
  sudo -n install -m 0755 linux-amd64/helm /usr/local/bin/helm
)
```

<a id="verify-helm"></a>

**Both paths** — Check the installed binary and the versions used by the operator and sudo.

```bash
# Check the installed path and digest to catch a different Helm binary on PATH.
test "$(command -v helm)" = /usr/local/bin/helm
printf '%s\n' '92e191314f44aac173711bb0247c38c727f3ddf65ad16a01c0861d509a63a9e1  /usr/local/bin/helm' | sha256sum -c -
# Confirm the operator and sudo both run the required Helm version.
helm version --template '{{.Version}}' | grep -Fx v4.2.4
sudo -n helm version --template '{{.Version}}' | grep -Fx v4.2.4
```

**Expected result** — The digest matches the approved binary and both version checks print `v4.2.4`.

<a id="lock-the-sf-inputs-from-this-handoff"></a>

<a id="14-lock-the-handoff-dependent-sf-inputs"></a>

#### 6.1.5 Lock the handoff-dependent SF inputs

**Run on** — `cp1` · operator · same `artifacts/f5` shell

The device plugin needs the PCI address and Scalable Function (SF) number
of each port on **this card**. Read both from the verified handoff. Values from a previous
installation can select the wrong interface.

Load the profile from the package root two levels up. Copy the two manifests into a new private directory for this run.

```bash
# Create a private directory for this handoff's network settings.
set -euo pipefail
source ../../private/run.env
BP_SF_INPUTS="$PWD/private/cluster-inputs-$BP_RUN"
test ! -e "$BP_SF_INPUTS"
mkdir -m 0700 "$BP_SF_INPUTS"

# Edit copies so the SF selectors and network attachments can match this card.
cp observed/network/sriovdp-v3.11.0/sf-cm.json "$BP_SF_INPUTS/sf-cm.json"
cp observed/network/nad/network-attachments.yaml "$BP_SF_INPUTS/network-attachments.yaml"
```

Edit only the copies in this directory.

Open `data["config.json"]` in the copied `sf-cm.json`. For each entry in
`resourceList`, build the single `rootDevices` value by joining the current
port's `pf_bdf`, a literal `#` and its `sf_number`. Use the private
[handoff record](onboarding.md#564-read-the-preparation-record).

| Port in `ports` | `rootDevices` value | Resource in the supplied profile | Network attachment |
| --- | --- | --- | --- |
| External, PF 0 | `<external pf_bdf>#1` | `nvidia.com/bf3_p0_sf` | `sf-external` |
| Internal, PF 1 | `<internal pf_bdf>#1` | `nvidia.com/bf3_p1_sf` | `sf-internal` |

1. Compare both example PCI addresses with the handoff. Replace any that differ and keep the `#1` suffix. Keep `deviceType` set to `auxNetDevice` and `auxTypes` to `["sf"]`.
2. Match `resourcePrefix/resourceName` to the `k8s.v1.cni.cncf.io/resourceName` annotation in `network-attachments.yaml` and to the F5 manifests. Carry any site-specific resource names into the node checks.
3. Check both roles even if neither file needed editing. Stop on any mismatch and correct the copies before generating their checksums.

```bash
# Save and verify both hashes so the two network files can be checked together.
(
  cd "$BP_SF_INPUTS"
  test ! -e SHA256SUMS
  sha256sum sf-cm.json network-attachments.yaml > SHA256SUMS
  sha256sum -c SHA256SUMS
)

# Print the manifest digest so you can identify the approved pair later.
sha256sum "$BP_SF_INPUTS/SHA256SUMS"
```

**Expected result** — Both SF selectors match this handoff. The checksums pass for the two private manifests.

Keep the manifest path and digest with the source manifest references, the original handoff `run_id` and the results of both selector comparisons.
Only cp1 uses this directory. Keep the first adapted package unchanged on
every host. Version corrections separately and record which checks to repeat.

<a id="acquire-the-remaining-cluster-dependencies"></a>

<a id="15-acquire-the-remaining-cluster-dependencies"></a>

<a id="15-download-dependencies-and-install-gateway-api-definitions"></a>

#### 6.1.6 Download dependencies and install Gateway API definitions

**Run on** — `cp1` · sudo · same `artifacts/f5` shell

**Download and verify** — Keep the Gateway API `v1.4.1` experimental CRD file and record its SHA-256 digest. Stop if verification fails.

```bash
# Verify the Gateway API download before registering its resource types.
curl -fLsS https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.4.1/experimental-install.yaml -o artifacts/gateway-api-v1.4.1.yaml

printf '%s\n' '553327e0ff32a1a2be446bf93823c8413cf9253ac6a6d5407eebd1e8d269f69e  artifacts/gateway-api-v1.4.1.yaml' | sha256sum -c -
```

<a id="apply-gateway-api"></a>

**Cluster change** — Confirm the intended cluster on `cp1`. Apply the verified definitions and wait for `Established` before continuing.

```bash
# Register the Gateway API types and wait until Kubernetes accepts them.
sudo kubectl --kubeconfig=/etc/kubernetes/admin.conf apply --server-side -f artifacts/gateway-api-v1.4.1.yaml

sudo kubectl --kubeconfig=/etc/kubernetes/admin.conf wait --for=condition=Established --timeout=120s -f artifacts/gateway-api-v1.4.1.yaml
```

**Download the NFS CSI driver chart**

Add the upstream chart repository and download version `4.13.4` of the NFS Container Storage Interface (CSI) driver.

```bash
# Download the selected NFS driver chart for verification before installation.
helm repo add csi-driver-nfs https://raw.githubusercontent.com/kubernetes-csi/csi-driver-nfs/master/charts
helm repo update csi-driver-nfs
helm pull csi-driver-nfs/csi-driver-nfs --version 4.13.4 --destination artifacts
```

Verify version `4.13.4` and the archive SHA before installation. The reference SHA-256 for `artifacts/csi-driver-nfs-4.13.4.tgz` is `3b923d981776f37b19808a3ad790d88517ff437ffce6fa1b97e3a10bb5f771a6`.

Before proceeding, confirm that the NFS export server and path referenced by the StorageClass exist and have been tested.

---

<a id="cluster-02-network-storage-and-cert-manager"></a>
<a id="cluster-02-install-networking-storage-and-cert-manager"></a>

<a id="2-install-networking-storage-and-cert-manager--cluster-02"></a>

<a id="62-install-networking-storage-and-cert-manager--cluster-02"></a>

### 6.2. Install networking, storage and cert-manager

**Run on** — `cp1` · sudo · `artifacts/f5`

Use the reviewed packages and tested NFS configuration.

After reconnecting, return to `artifacts/f5`, [check sudo access](start-here.md#sudo-access) and recalculate `BP_WINDOW_SECONDS` as in step 6.1.

Use the two private manifests saved in [6.1.5](#lock-the-sf-inputs-from-this-handoff). Both checksums must pass before you install the plugin.

```bash
# Recheck both files before the device plugin advertises the selected SFs.
set -euo pipefail
source ../../private/run.env
BP_SF_INPUTS="$PWD/private/cluster-inputs-$BP_RUN"
(cd "$BP_SF_INPUTS" && sha256sum -c SHA256SUMS)
```

<a id="21-install-multus-and-the-sr-iov-device-plugin"></a>

#### 6.2.1 Install Multus and the SR-IOV device plugin

**Run on** — `cp1` · sudo · same `artifacts/f5` shell

<a id="restore-cluster-functions"></a>

**Define the two shortcuts** — `k` runs `kubectl` and `h` runs Helm. Both use the control plane’s admin configuration. After reconnecting, restore the functions with this block.

```bash
# Stop on errors and keep any new files private.
set -euo pipefail
umask 077

# Run kubectl and Helm against the same cluster without password prompts.
k() {
  sudo -n kubectl --kubeconfig=/etc/kubernetes/admin.conf "$@"
}

h() {
  sudo -n helm --kubeconfig=/etc/kubernetes/admin.conf "$@"
}
```

**Restoring a shell?** Return to the interrupted check after defining the functions. If you came from 6.3, [recheck the saved inputs](#recheck-sf-inputs). Skip the installation commands below.

**First installation** — Multus connects pods to additional networks. Install it and wait until Kubernetes recognizes `NetworkAttachmentDefinition` resources.

```bash
# Install Multus and wait for the API used to attach extra pod networks.
k apply -f observed/network/multus-v4.3.1/multus.yaml

k wait crd/network-attachment-definitions.k8s.cni.cncf.io --for=condition=Established --timeout=60s
```

Install the SR-IOV device plugin with the verified SF selectors so Kubernetes can offer the BF3 interfaces to TMM.

```bash
# Publish the SFs selected for this BF3 through the device plugin.
k apply -f "$BP_SF_INPUTS/sf-cm.json" -f observed/network/sriovdp-v3.11.0/sriovdp.yaml
```

Wait for both DaemonSets to finish rolling out.

```bash
# Wait for both network components to roll out before checking the node.
k rollout status daemonset/kube-multus-ds -n kube-system --timeout=180s

k rollout status daemonset/kube-sriov-device-plugin -n kube-system --timeout=180s

# Inspect what Kubernetes can allocate to pods on BF3.
k get node "$BP_NODE" -o 'jsonpath={.status.allocatable}{"\n"}'
```

**Expected result** — Both rollouts finish. The plugin can become Ready before the SFs appear. Continue with NFS CSI and cert-manager. Check both SFs in [6.2.4](#624-check-the-live-bf3-node) after those installations.

<a id="22-install-nfs-csi"></a>

#### 6.2.2 Install NFS CSI

**Run on** — `cp1` · same `artifacts/f5` shell with `h` and `k`

Confirm that the NFS export passed the [step 4 checks](baseline-bf3.md#43-test-nfs-access-and-clean-up--base-02).

> [!WARNING]
> The default `nfs` StorageClass sets `mountPermissions: "0777"`. Provisioning can make the CSI share root and volume directories writable by any user who can reach them, including local users on the NFS host. Use a dedicated test share and trusted clients. Stop if the storage owner has not approved this access.

```bash
# Install the verified driver and StorageClass so F5 can use NFS volumes.
h install csi-driver-nfs artifacts/csi-driver-nfs-4.13.4.tgz -n kube-system -f observed/network/nfs-csi-v4.13.4/values.yaml --wait --timeout=180s

k apply -f observed/network/nfs-csi-v4.13.4/storageclass.yaml
```

**Expected result** — The driver installation and StorageClass application succeed. Step 4 verified access to the share. A bound application volume later confirms provisioning.

<a id="23-install-cert-manager-and-configure-the-internal-ca"></a>

#### 6.2.3 Install cert-manager and configure the internal CA

**Run on** — `cp1` · sudo · same `artifacts/f5` shell

F5 uses an internal certificate authority (CA) to sign certificates. Verify both the chart signature and the archive checksum before installation.

```bash
# Download the signing key and verify the cert-manager chart signature.
curl -fsSL --max-time 30 https://cert-manager.io/public-keys/cert-manager-keyring-2021-09-20-1020CF3C033D4F35BAE1C19E1226061C665DF13E.gpg -o artifacts/cert-manager-keyring.gpg

helm pull oci://quay.io/jetstack/charts/cert-manager --version v1.21.2 --verify --keyring artifacts/cert-manager-keyring.gpg --destination artifacts
```

```bash
# Match the signed chart to the exact archive used for this deployment.
printf '%s\n' '73a56e1728edd6c99f1f31082618c3259d279a76b7ebd3d4bdc5475c2442d34a  artifacts/cert-manager-v1.21.2.tgz' | sha256sum -c -
```

Install cert-manager, create the signing certificate and wait for the CA issuer.

```bash
# Install cert-manager and configure the internal issuer for F5 certificates.
h install cert-manager artifacts/cert-manager-v1.21.2.tgz -n cert-manager --create-namespace -f observed/cert-manager/values.yaml --wait --timeout=180s

k apply -f observed/cert-manager/f5-cne-cluster-issuer.yaml

# Wait for the signing certificate and issuer before requesting certificates.
k wait certificate/f5-cne-internal-signing-cert -n cert-manager --for=condition=Ready --timeout=120s

k wait clusterissuer/f5-cne-internal-ca --for=condition=Ready --timeout=120s
```

**Expected result** — Both the internal signing certificate and CA issuer are `Ready`.

<a id="24-validate-the-cluster-and-repeat-the-handoff-check"></a>

<a id="24-check-the-live-bf3-node"></a>

#### 6.2.4 Check the live BF3 node

**Run on** — `cp1` · sudo · keep the current shell or restore the profile after reconnecting

Use the [verified cluster](onboarding.md#562-check-the-cluster-identity). A Ready DaemonSet can precede SF registration.

**Step 6 only** — Wait for both resources. Record times and exit codes. During recovery, use [step 9’s bounded waits](recovery-validation.md#capture-selected-state) and [skip to the node comparison](#live-node-fields).

```bash
# Require a Ready BF3 before checking the resources it advertises.
sudo -n kubectl --kubeconfig=/etc/kubernetes/admin.conf wait \
  --for=condition=Ready --timeout=180s "node/$BP_NODE"
# Require one of each SF in both total capacity and allocatable resources.
for map in capacity allocatable
do
  for sf in bf3_p0_sf bf3_p1_sf
  do
    sudo -n kubectl --kubeconfig=/etc/kubernetes/admin.conf wait "node/$BP_NODE" \
      --for="jsonpath={.status.$map.nvidia\\.com/$sf}=1" --timeout=60s
  done
done
```

<a id="live-node-fields"></a>

**Run on** — `cp1` · sudo · `artifacts/f5` in step 6 or the package root in step 9

Keep the current shell with `set -euo pipefail` and `umask 077`.

Compare these fields with the handoff and frozen SF inputs. Check both resource maps even if the node is Ready. Allocatable is the schedulable total, including resources already in use.

| Node field | Required result |
| --- | --- |
| `metadata.name`, `status.addresses` | `BP_NODE` and an `InternalIP` equal to `BP_BF3_IP`. |
| `status.conditions` | `Ready` is `True`. |
| `spec.taints` | An entry with key `dpu`, value `true` and effect `NoSchedule`. |
| `status.capacity` **and** `status.allocatable` | Each has at least `4Gi` of `hugepages-2Mi` and exactly `1` each of `nvidia.com/bf3_p0_sf` and `nvidia.com/bf3_p1_sf`. |

Save the complete JSON in a new private file on cp1 for each check. Record the path with the current run and phase. If your SF names differ, update both the waits and the summary to match the frozen inputs.

```bash
# Save a fresh node snapshot so later checks can use the same evidence.
BP_NODE_DIR=$(mktemp -d private/node-check.XXXXXXXX)
BP_NODE_FILE="$BP_NODE_DIR/node.json"
printf 'Full node record: %s/%s\n' "$PWD" "$BP_NODE_FILE"
timeout 30s sudo -n kubectl --kubeconfig=/etc/kubernetes/admin.conf get node "$BP_NODE" -o json \
  > "$BP_NODE_FILE"
# Print node identity, placement limits, hugepages and both SFs for comparison.
python3 - "$BP_NODE_FILE" <<'PY'
import json, sys
with open(sys.argv[1]) as f:
    node = json.load(f)
s = node["status"]
print("Node", node["metadata"]["name"])
print("InternalIP", [a["address"] for a in s["addresses"] if a["type"] == "InternalIP"])
print("Ready", [c["status"] for c in s["conditions"] if c["type"] == "Ready"])
print("Taints", node["spec"].get("taints", []))
for key in ("capacity", "allocatable"):
    for resource in ("hugepages-2Mi", "nvidia.com/bf3_p0_sf", "nvidia.com/bf3_p1_sf"):
        print(key, resource, s[key].get(resource, "MISSING"))
PY
```

**Expected result** — Compare the printed values with every row of the table. The Python block displays the fields for you to check. Stop on a failed read, missing value or mismatch.

**Where to continue after the node check**

| You came from | Next action |
| --- | --- |
| Step 9 · read-only | [Compare F5](f5-deployment.md#service-snapshot), then [save the snapshot on cp1](recovery-validation.md#final-cluster-snapshot). Keep the original deadline. |
| 6.2 · first check | Record the node check results. Confirm the Multus and SR-IOV rollouts, NFS client tests, CSI driver and StorageClass, signing certificate and CA issuer. [Continue to 6.3](#cluster-03-far-access-and-otel-pki). |
| 6.3 · second check | Save the result and [go to Verify](#verify). Skip the registry and certificate setup below. |

---

<a id="cluster-03-far-access-and-otel-pki"></a>
<a id="cluster-03-configure-far-access-and-otel-pki"></a>

<a id="3-configure-registry-access-and-certificates--cluster-03"></a>

<a id="63-configure-registry-access-and-certificates--cluster-03"></a>

### 6.3. Configure registry access and certificates

**Run on** — `cp1` · sudo · `artifacts/f5`

Keep this shell open through the network attachment step.

**After reconnecting** — Return to `artifacts/f5`, [check sudo access](start-here.md#sudo-access) and [restore only the `k` and `h` functions](#restore-cluster-functions). Return here before running any installation commands.

<a id="recheck-sf-inputs"></a>

**All sessions** — Verify the two private SF inputs before using them again.

```bash
# Recheck the approved SF files before creating the network attachments.
set -euo pipefail
source ../../private/run.env
BP_SF_INPUTS="$PWD/private/cluster-inputs-$BP_RUN"
(cd "$BP_SF_INPUTS" && sha256sum -c SHA256SUMS)
```

<a id="31-configure-far-authentication"></a>

#### 6.3.1 Configure FAR authentication

**Run on** — MyF5 · authorized registry user

Obtain the approved F5 Artifact Registry (FAR) key through MyF5.

> [!WARNING]
> Keep the FAR key, Docker configuration and Helm credentials in the protected working directory. Leave shell tracing off.

**Run on** — `cp1` · operator · original `artifacts/f5` session

Keep the key and Helm configuration private.

Save the base64 service-account representation as `private/cne_pull_64.json` in this shell. From the package root the path is `artifacts/f5/private/cne_pull_64.json`. Confirm the encoding against the instructions for this F5 release. Keep the key and Helm credentials out of logs and evidence exports.

Sign in with the FAR key. Helm saves both charts in `artifacts/` under the current `artifacts/f5` directory.

```bash
# Protect new registry files and use the cluster's admin configuration.
set -euo pipefail
umask 077

k() {
  sudo -n kubectl --kubeconfig=/etc/kubernetes/admin.conf "$@"
}

# Read the key from a file and isolate the Helm login from other sessions.
export HELM_REGISTRY_CONFIG="$PWD/private/helm-registry.json"
test ! -e "$HELM_REGISTRY_CONFIG"
helm registry login repo.f5.com --username _json_key_base64 --password-stdin < private/cne_pull_64.json

# Download the selected operator and certificate generator for verification.
helm pull oci://repo.f5.com/charts/f5-lifecycle-operator --version v2.30.0-0.5.2 --destination artifacts

helm pull oci://repo.f5.com/utils/f5-cert-gen --version 0.9.3 --destination artifacts
```

Verify both archive hashes before using either chart.

```bash
# Check both F5 archives before extracting or using them.
printf '%s\n' \
  '60d65b46ce7d2020388568aa0b54066f58adbc4d8344ccdcfbcc63342c5e9fb8  artifacts/f5-lifecycle-operator-v2.30.0-0.5.2.tgz' \
  'dde7d2a2134bb57937502fe80cb46cdeddaebe9e8d4726ffd07f5683646218fe  artifacts/f5-cert-gen-0.9.3.tgz' \
  | sha256sum -c -
```

**Expected result** — The F5 Artifact Registry (FAR) login succeeds and both chart hashes match.

<a id="32-create-namespaces-and-image-pull-secrets"></a>

#### 6.3.2 Create namespaces and image-pull secrets

**Run on** — `cp1` · sudo · `artifacts/f5` with `k` and the private FAR key

Create one namespace for the F5 controllers and one for the instance.

```bash
# Separate F5 control components from the application instance.
for ns in f5-cne-core f5-bnk-instance
do
  k create namespace "$ns"
done
```

The Python block reads the FAR key and writes a private Docker configuration for both image-pull secrets. Keep this file out of logs.

```bash
# Convert the registry key into a private Docker login file for image pulls.
python3 - <<'PYS'
import pathlib, json, base64

key = pathlib.Path('private/cne_pull_64.json').read_text().strip()
assert key

p = pathlib.Path('private/far-dockerconfig.json')
p.write_text(json.dumps({
    'auths': {
        'repo.f5.com': {
            'auth': base64.b64encode(
                ('_json_key_base64:' + key).encode()
            ).decode()
        }
    }
}))
p.chmod(0o600)
PYS
```

Create the image-pull secret in both namespaces.

```bash
# Allow pods in each namespace to pull the approved F5 images.
for ns in f5-cne-core f5-bnk-instance
do
  k create secret generic far-pull-secret -n "$ns" \
    --type=kubernetes.io/dockerconfigjson \
    --from-file=.dockerconfigjson=private/far-dockerconfig.json
done
```

**Expected result** — The image-pull secret exists in both namespaces. Keep the Docker configuration private.

<a id="33-configure-otel-certificates-and-network-attachments"></a>

#### 6.3.3 Configure OTEL certificates and network attachments

**Run on** — `cp1` · sudo · same `artifacts/f5` shell with `k`

Apply the OpenTelemetry (OTEL) certificate resources and wait for every certificate in `f5-cne-core` to become Ready.

```bash
# Request telemetry certificates and wait for issuance before installing F5.
k apply -f observed/flo/otel-certs.yaml

k wait certificate --all -n f5-cne-core --for=condition=Ready --timeout=120s
```

Create the two network attachments from the verified private copy.

```bash
# Create the network attachments TMM needs to use the selected BF3 ports.
k apply -f "$BP_SF_INPUTS/network-attachments.yaml"
```

**Expected result** — The OTEL certificates are Ready and the cluster has accepted the network attachment definitions for this run.

<a id="cluster-04-patched-flo-cwc-and-cne"></a>
<a id="cluster-05-connected-license"></a>
<a id="cluster-06-application-and-gatewayclass"></a>
<a id="cluster-07-address-reservation-and-traffic-resources"></a>

#### 6.3.4 Repeat the BF3 node check

**Run on** — `cp1` · sudo · current cluster context

Repeat the [live node check](#624-check-the-live-bf3-node) with the same SF inputs. Stop on timeout or a missing resource even if the device plugin is Ready.

**Expected result** — Both resources still match the handoff. [Go to Verify](#verify) without repeating the registry setup.

---

## Verify

- [ ] Networking, NFS storage, Gateway API and certificate services are ready.
- [ ] Registry access, pull secrets and both network attachments are verified.
- [ ] BF3 is `Ready`. [Capacity and allocatable resources](#624-check-the-live-bf3-node) each show both SFs once and at least 4 GiB of 2 MiB hugepages.


---

[↑ Top](#6-install-cluster-dependencies) · [Overview](README.md) · [All steps](README.md#prepare-the-environment) · [References](README.md#references) · [← Previous](onboarding.md) · [Next → 7. Deploy the F5 service](f5-deployment.md)
