<a id="5-onboard-and-hand-off"></a>

# 5. Onboard BlueField-3 with sZTP

**Step 5 of 9** · [Overview](README.md) · [All steps](README.md#prepare-the-environment) · [References](README.md#references) · [← Previous](baseline-bf3.md) · [Next →](cluster-deployment.md)

Use Xverse to configure BF3 and join it to Kubernetes. Confirm that the client found Xverse through DHCP and that the onboarding record (`handoff.json`) matches this deployment.

<a id="prerequisites"></a>

## Before you begin

- **Cluster** — [Step 4](baseline-bf3.md#verify) is complete. Both existing nodes are `Ready`. BF3 can reach the cluster and the NFS server.
- **BF3** — Credentials are valid. The client is disabled and stopped. Provisioning has never started on this installation. A discovery-only diagnostic is allowed.
- **Xverse** — You have access to the approved service. Leave the client’s server address unset. Verify [DHCPv4 option 143](start-here.md#123-arrange-dhcpv4-option-143) before activation.

<a id="procedure"></a>

## In this step

| Start here | Where you work | What you finish |
| --- | --- | --- |
| [5.1 · Device](#51-confirm-the-device-and-service--xverse-01) | Xverse | Match the card, service and scripts. |
| [5.2 · Cluster CA and token](#create-the-join-token) | `cp1` | Prepare the CA hash and token. |
| [5.3 · Xverse scripts](#53-save-and-verify-the-device-settings--xverse-02) | Xverse → workstation | Save and verify the scripts. |
| [5.4 · Activation](#54-check-dhcp-discovery-and-activate-the-device--xverse-03) | BF3 → workstation → Xverse | Verify DHCP discovery, then activate once. |
| [5.5 · First start](#55-start-and-observe-onboarding--disc-01-and-sztp-01) | BF3 | Verify one client start and its completion report. |
| [5.6 · Handoff](#56-verify-cluster-membership-and-the-handoff--handoff-01) | `cp1` → Xverse → BF3 ↔ `cp1` | Revoke the token, confirm receipt and check the handoff. |

[Verify](#verify)

Start at [5.1](#51-confirm-the-device-and-service--xverse-01) after step 4.

> [!WARNING]
> Keep settings and exports on a private workstation. Keep credentials and sensitive screenshots out of logs. Follow the [instructions for your client version](start-here.md#client-delivery).

---

<a id="xverse-01-prepare-an-existing-service"></a>

<a id="1-confirm-the-device-and-service--xverse-01"></a>

<a id="51-confirm-the-device-and-service--xverse-01"></a>

### 5.1. Confirm the device and service

**Run on** — [Xverse](https://www.fusionlayer.com/xverse) web interface · authorized operator

1. Confirm the approved service and endpoint.
2. Match the **DMI product serial** and device certificate to the registered BF3. If the record is missing, [complete registration and trust in 4.5](baseline-bf3.md#register-device). Keep the devlink serial for the handoff in 5.6.
3. In **Setup**, select **BIG-IP Next for Kubernetes (DPU)** as the only service. If another service is active, stop and check with the device owner.
4. **Switch On** replaces the pre script and clears **Configuration**. Confirm **Switch On → Continue** only for a new or explicitly cleared device. Switching the service off removes its settings.
5. Get the approved pre and post templates from the Xverse operator before editing. Check both against the [versions for this profile](bom.md#bluefield-3-and-sztp). Keep these originals private and separate from the device exports.

**Expected result** — The registered BF3 has the intended service and both approved scripts. Stop if the device, service or either version differs.

---

<a id="create-the-join-token"></a>
<a id="2-create-the-bf3-join-token-and-calculate-the-ca-hash--xverse-02"></a>

<a id="2-prepare-the-kubernetes-join-settings--xverse-02"></a>

<a id="52-prepare-the-kubernetes-join-settings--xverse-02"></a>

### 5.2. Prepare the Kubernetes join settings

Use the [control plane verified in step 3](baseline-cluster.md#verify). Keep the same Bash session open through all three tasks. You will enter both values in [Xverse in 5.3](#53-save-and-verify-the-device-settings--xverse-02).

> [!WARNING]
> **Before creating a token**, confirm who receives the scripts. Activation can send both scripts, including the live token, to an external assessment service. Findings can repeat the token. Use this profile only where that disclosure is authorized. Otherwise stop here. Revoke a disclosed token on `cp1` with `sudo kubeadm token delete '<PUBLIC_TOKEN_ID>'` if you abandon the run or discover an unintended disclosure.

| Xverse field | What BF3 uses it for | What to copy |
| --- | --- | --- |
| `K8S_CA_HASH` | Check that the cluster uses the expected certificate authority (CA) | The entire `sha256:…` line |
| `K8S_JOIN_TOKEN` | Authenticate the request to join Kubernetes | The contents of the private token file |

<a id="calculate-the-ca-public-key-hash"></a>

#### 5.2.1 Calculate the CA public key hash

**Run on** — `cp1` · sudo · package root

```bash
# Stop if any stage fails so an empty input cannot yield a misleading hash.
set -euo pipefail
# Hash the CA public key in DER format so BF3 can verify the cluster.
ca_hash=$(
  sudo openssl x509 -in /etc/kubernetes/pki/ca.crt -pubkey -noout |
    openssl pkey -pubin -outform DER |
    sha256sum | awk '{print $1}'
)
# Check the digest length and print the value with the required prefix.
test "${#ca_hash}" -eq 64
printf 'sha256:%s\n' "$ca_hash"
```

**Expected result** — One line with `sha256:` and 64 hexadecimal digits. Stop on an error or incomplete output.

On `cp1`, set `BP_CA_HASH` in `private/run.env` to the whole printed line. Include the `sha256:` prefix exactly once.

<a id="create-a-two-hour-token-for-bf3"></a>

#### 5.2.2 Create the BF3 token just before provisioning

**Run on** — `cp1` · sudo · same Bash session

Revoke any `worker1` token from step 3 first. If you reconnected, repeat [the CA calculation](#521-calculate-the-ca-public-key-hash) before creating the token.

> [!WARNING]
> Keep tracing off. Keep the token out of logs, screenshots, `run.env` and shared files.

```bash
# Catch CA hash copy errors before issuing a token.
set -euo pipefail
source ./private/run.env
test "$BP_CA_HASH" = "sha256:$ca_hash"

# Keep the new token private and tie its file name to this run.
umask 077
token_file="private/bf3-token-$BP_RUN.txt"

# Stop if the path already exists, even as a broken link.
test ! -e "$token_file"
test ! -L "$token_file"

# Write the secret to a new file without displaying it.
(
  set -o noclobber
  sudo kubeadm token create --ttl 2h > "$token_file"
)
# Check for a nonempty file and restrict access to its owner.
test -s "$token_file"
chmod 600 "$token_file"
printf 'Token saved to %s\n' "$token_file"
```

**Expected result** — The command prints only the save confirmation, for example `Token saved to private/bf3-token-reference-01.txt`. File mode `600` limits access to the owner.

| If the check fails | What to do |
| --- | --- |
| Hash mismatch | Check `BP_CA_HASH` for a copy error. |
| File exists or token creation failed | Review the earlier attempt before issuing another token. Never overwrite the file. |

<a id="record-the-public-id-and-expiry"></a>

#### 5.2.3 Record the public ID and expiry

**Run on** — `cp1` · sudo · same Bash session

Keep the filter in place. The unfiltered list contains secrets. You need the ID before the dot to [revoke the token after the join](#revoke-the-bf3-token).

```bash
# Extract the six-character public ID for revocation after the join.
token_id=$(cut -s -d. -f1 "$token_file")
test "${#token_id}" -eq 6
# Show only that ID and its expiry so no token secrets reach the terminal.
sudo kubeadm token list |
  awk -v id="$token_id" 'index($1, id ".") == 1 {print id, $3}'
```

**Expected result** — One six-character public ID and its UTC expiry time (column `$3` in the token list). Stop if the result is missing, ambiguous or the token will expire before the join.

Keep the public ID for [revocation after the join](#563-confirm-the-join-and-revoke-the-bf3-token). Keep the UTC expiry with the public ID for the check before activation. Keep the token itself out of logs.

---

<a id="xverse-02-set-the-private-pre-payload"></a>
<a id="3-save-the-device-settings--xverse-02"></a>

<a id="53-save-and-verify-the-device-settings--xverse-02"></a>

### 5.3. Save and verify the device settings

Prepare the two scripts that Xverse will deliver to BlueField-3. Activation follows the DHCP check in step 5.4.

#### 5.3.1 Enter the settings in Xverse

**Run on** — Xverse web interface · authorized operator

1. Open the BF3 device you verified in step 5.1 and select **Pre-configuration**.
2. Check that the scripts accept the inputs below and support progress schema `2` and handoff schema `1.1`. Stop on any mismatch.
3. Enter the actual values for this run. Xverse cannot read your local `run.env`. The **Initial configuration** field cannot supply these settings.

**Network and storage**

| Pre setting | Source | Example value |
| --- | --- | --- |
| `DPU_MGMT_ROUTE_DESTINATION_CIDR` | Allocated node network | `10.203.0.0/24` |
| `DPU_MGMT_ROUTE_GATEWAY_IP` | `BP_API_GATEWAY` | `172.22.1.5` |
| `HANDOFF_NFS_MOUNT_SOURCE` | `BP_HANDOFF_SOURCE` | `10.203.0.1:/srv/nfs/opi-bnk-handoff` |

**Kubernetes and DOCA**

| Pre setting | Source | Value for this profile |
| --- | --- | --- |
| `K8S_API_SERVER_ENDPOINT` | `BP_API_IP` plus port `6443` | Example `10.203.0.10:6443` |
| `K8S_DEB_PACKAGE_VERSION` | [Bill of materials](bom.md#kubernetes-and-networking) | `1.35.9-1.1` |
| `K8S_NODE_NAME` | `BP_NODE` | `bf3` |
| `DOCA_RELEASE` | Approved release and installed BFB | Both must match `3.5.0` |

**Join credentials from cp1 · step 5.2**

> [!WARNING]
> Keep the pre script, exports and assessment results private even after token expiry. Never put a live token in a sandbox or troubleshooting prompt.

| Pre setting | Source | What to enter |
| --- | --- | --- |
| `K8S_CA_HASH` | [CA hash on cp1](#521-calculate-the-ca-public-key-hash) | All of `BP_CA_HASH`, including `sha256:` exactly once |
| `K8S_JOIN_TOKEN` | [Private token file on cp1](#522-create-the-bf3-token-just-before-provisioning) | The full token. The six-character public ID is insufficient. |

Leave **Post-configuration** at the reviewed version. Choose **Save Script**.

**Expected result** — Xverse confirms the save for this BF3. Leave the device inactive. If the update is unconfirmed, check the selected device and both scripts before saving again. Do not toggle the service to retry.

---

#### 5.3.2 Verify the saved scripts

**Run on** — Private workstation · tester · protected run directory

1. Get both complete scripts saved for this BF3 from the Xverse operator. Use a fresh, owner-only directory outside the package. An editor preview can truncate a long script. Reject partial copies.
2. Compare each export with its original from 5.1. Only the nine pre settings may change. Match each to its source in 5.3.1, including the private token. If saving removed a final line break, verify that difference separately. Stop on any other change.
3. Save the pair as `reviewed-pre.sh` and `reviewed-post.sh`. Protect them and record their hashes for the [final comparison](#compare-exports). Keep the originals unchanged.

```bash
# Protect the approved scripts and record their hashes without printing their contents.
set -euo pipefail
chmod 600 reviewed-pre.sh reviewed-post.sh
sha256sum reviewed-pre.sh reviewed-post.sh
```

<a id="replace-expired-token"></a>

> [!IMPORTANT]
> **Expired token before activation** — Stop before activation. On `cp1`, confirm expiry against the recorded public ID. Retain the public ID and expiry. Follow the site’s retention policy to archive the expired file privately before creating its replacement. The [creation block](#522-create-the-bf3-token-just-before-provisioning) stops if its file still exists.
>
> Repeat 5.2.1–5.2.3 and record the replacement ID and expiry. Update `K8S_JOIN_TOKEN` in Xverse, save and review both exports again. If provisioning already started, use [failure handling](#failure-handling).

<details>
<summary>How the scripts share settings and what the hashes verify</summary>

Pre identifies the single active `mlxbf_gige` out-of-band management interface and its IPv4 address. It writes the settings atomically to `/run/opi-bnk-onboard/inputs.json` for the separate post process. The file mode is `0600` and the directory mode is `0700`.

The SHA-256 reported by the post script is informational. The package manifest, export comparisons and Kubernetes CA checks remain required.

</details>

<a id="533-confirm-readiness-for-dhcp-discovery"></a>

Keep the device inactive. [Test DHCP discovery](#541-test-the-installed-client-configuration) before activation.

---

<a id="xverse-03-discovery-and-activation"></a>

<a id="4-check-dhcp-discovery-and-activate-the-device--xverse-03"></a>

<a id="54-check-dhcp-discovery-and-activate-the-device--xverse-03"></a>

### 5.4. Check DHCP discovery and activate the device

Keep the Xverse operator available and preserve the existing network settings and lease.

| Check | What it proves |
| --- | --- |
| [Required before activation](#541-test-the-installed-client-configuration) | The installed configuration lets the client select Xverse through DHCPv4 option 143. |
| **Required at [first start](#553-identify-the-service-start)** | The running service selects that source, authenticates to Xverse and receives the scripts. |

<a id="check-discovery-with-the-service-configuration"></a>

#### 5.4.1 Test the installed client configuration

**Run on** — BF3 · sudo · package root

1. Confirm the sZTP client identity, option 143 encoding and expected endpoint against the [DHCP reservation and option 143](start-here.md#123-arrange-dhcpv4-option-143) approved by the DHCP owner.
2. Check that the installed client supports the discovery-only command below. It uses the service configuration and stops before provisioning.

```bash
# Check that the installed configuration lets DHCP supply the server address.
sudo timeout -k 3s 50s /usr/local/bin/sztp-client --discover-only-dhcp4 --discover-stop-on-success --config=/etc/sztp-client/config.yaml
```

**Expected result** — The client selects the approved endpoint from DHCPv4. For the [tested client](https://github.com/fl-sztp/sztp-client/blob/0b3fe5e74b02a9067937d06b727fa4b6c03192ac/discovery_report.go), require both lines below with the approved host and port.

```text
Configured server: not found / not configured
Effective bootstrap server: "https://<APPROVED_HOST>:<PORT>" (source: "DHCPv4")
```

> [!WARNING]
> Stop if discovery fails, the endpoint differs or a server is preset. This applies even when the configured address matches the DHCP offer.

Keep the DHCP administrator’s confirmed option 143 encoding with your run records. The endpoint alone does not establish the wire encoding. Verify the device identity, certificate validity and key pairing separately. The diagnostic does not authenticate to Xverse.

#### 5.4.2 Check the final exports

**Run on** — Private workstation · protected run directory

Obtain a fresh export of both saved scripts for this BF3 from the Xverse operator. Save it as `exported-pre.sh` and `exported-post.sh` alongside the reviewed pair. Do not copy the reviewed files or normalize line endings.

<a id="compare-exports"></a>

**Compare the files** — Run this block in the directory containing all four files. The pre script contains the join token. Keep file contents out of logs.

```bash
# Stop at the first access error or difference.
set -euo pipefail
# Limit access to the owner because the scripts can contain secrets.
chmod 600 exported-pre.sh exported-post.sh
# Compare each export byte for byte with the version approved for this run.
cmp reviewed-pre.sh exported-pre.sh
cmp reviewed-post.sh exported-post.sh
# Record the delivered hashes so the actual scripts can be identified later.
sha256sum exported-pre.sh exported-post.sh
```

**Expected result** — Both `cmp` commands finish silently with exit code `0`. Keep both versions and the two SHA-256 hashes with the protected files. Stop on any difference.

Confirm the token will remain valid through the join. If it expired, [replace it and repeat the delivery check](#replace-expired-token). Check the [F5 license](bom.md#licensing-and-access) covers the test window. Confirm [device and server trust](baseline-bf3.md#verify) and that the client is still stopped with no prior onboarding state.

#### 5.4.3 Activate the reviewed configuration once

**Run on** — Xverse web interface · authorized operator

1. Match the device, saved scripts, trust settings and token lifetime to the verified run.
2. At `Configured`, select **Activate Device** to start the assessment. Review its findings privately for this device. Stop on a missing result or unresolved error. Use **Ignore and Proceed** only if the service allows it and the responsible owner has explicitly accepted the reported risk. Record the decision without copying credentials.
3. Confirm activation once. The initial assessment alone does not activate the device. If the service uses different status labels, confirm the equivalents with its administrator.

**Expected result** — This device shows `Waiting` for its first connection. Stop before starting BF3 if activation is unconfirmed.

---

<a id="sztp-01-start-and-observe"></a>

<a id="5-start-and-observe-onboarding--disc-01-and-sztp-01"></a>

<a id="55-start-and-observe-onboarding--disc-01-and-sztp-01"></a>

### 5.5. Start and observe onboarding

Follow one service start from discovery through completion. Keep the boot ID and service invocation ID together. If the start does not complete, [5.5.7](#distinguish-the-states) separates the states.

Complete 5.5.1 before the start. A reboot requested by post is a separate action after completion. The [service recovery test](recovery-validation.md) belongs to step 9, after F5 and HTTP pass.

<a id="select-the-first-start"></a>

#### 5.5.1 Prepare for one start

**Run on** — BF3 · sudo · package root with the RShim console open

The start uses the scripts delivered by Xverse. Running the scripts directly in a shell falls outside this test.

- Check the approved window, device, Xverse activation, token lifetime and two `Ready` nodes.
- Verify the OOB reservation, credentials, clock and profile. Omit `server` from YAML and `--server` from the effective `ExecStart`.
- Match the restart policy, state path and read-only status check to the [client instructions](start-here.md#client-delivery). Confirm you can distinguish completion, a pending report and acknowledgement.
- Confirm the client has never run. Stop if you find saved completion or unfinished post work. Keep the reference client’s `/var/lib/sztp-client/onboarded.json` private.

> [!WARNING]
> The example unit retries failures automatically. Never start a second instance.

Save the boot ID outside `/run`. Enable the service without `--now` so it stays stopped.

```bash
# Save the starting boot ID so the reboot can be confirmed.
set -euo pipefail
umask 077
source ./private/run.env
test ! -e "private/before-sztp-$BP_RUN.boot"
cat /proc/sys/kernel/random/boot_id > "private/before-sztp-$BP_RUN.boot"
# Reload the unit and stop if the client is enabled, active or already started.
sudo systemctl daemon-reload
test "$(systemctl show -p UnitFileState --value sztp-client.service)" = disabled
test "$(systemctl show -p ActiveState --value sztp-client.service)" = inactive
test -z "$(systemctl show -p ExecMainStartTimestamp --value sztp-client.service)"
# Enable startup at boot and confirm the client is still stopped.
sudo systemctl enable sztp-client.service
sudo systemctl is-enabled sztp-client.service
test "$(systemctl show -p ActiveState --value sztp-client.service)" = inactive
```

**Expected result** — The service is enabled and inactive.

<a id="a-first-start-by-reboot"></a>

<a id="552-start-the-client-using-the-selected-method"></a>

#### 5.5.2 Start the client by rebooting BF3

**Run on** — BF3 Arm OS · sudo · RShim console

> [!WARNING]
> Confirm this is the allocated BF3 Arm OS and the authorized outage can begin. Reboot only BF3. Leave the host, VMs and storage running.

```bash
# Reboot BF3 once to test whether systemd starts onboarding automatically.
sudo systemctl reboot
```

**Expected result** — Reconnect using the verified BF3 identity. The boot ID changed and systemd launched the service on this boot. If the service failed to start, preserve the failure. A manual start cannot complete this test.

---

<a id="observe-the-chosen-start"></a>

#### 5.5.3 Identify the service start

**Run on** — BF3 · sudo · original package root

> [!NOTE]
> **From step 9** — [Read the service state](#read-current-service-state) on the new boot. Skip the first-start comparison.

**First start only** — After the reboot, compare the boot IDs and check the management address.

```bash
# Compare boot IDs and check the management address after reconnecting.
set -euo pipefail
source ./private/run.env
cat "private/before-sztp-$BP_RUN.boot" /proc/sys/kernel/random/boot_id
ip -brief -4 address show dev "$BP_OOB"
```

The first two lines are the saved and current boot IDs. They must differ.

<a id="read-current-service-state"></a>

**Each boot** — Define and call `sztp_state` on BF3. Each service start gets its own `InvocationID`, even on the same boot.

```bash
# Identify this service start so the log shows only its events.
sztp_state() {
  sudo systemctl show sztp-client.service -p ActiveState -p SubState -p Result \
    -p ExecMainStartTimestamp -p ExecMainExitTimestamp -p ExecMainStatus \
    -p NRestarts -p InvocationID
}
sztp_state
```

1. Record the current boot ID and full `InvocationID`. For step 9, use the new boot’s invocation.
2. If the ID is empty, find `_SYSTEMD_INVOCATION_ID` in this boot’s service journal. Stop if you cannot identify a single start.
3. [Read the journal](#read-invocation-journal) for this start.

**After an SSH interruption** — Package upgrades can temporarily stop SSH. Be prepared to wait, for example two minutes. Reconnect with the verified key. Check the current boot ID and repeat the service state read. Match both saved IDs before reading missed events. Never repeat the start command to resume monitoring.

<a id="read-invocation-journal"></a>

#### 5.5.4 Read the journal for that start

**Run on** — BF3 · sudo · same shell

Substitute the recorded 32-character hexadecimal ID. Keep the journal private. Sanitize logs before export and keep tracing off around credentials.

```bash
# Filter the current boot's journal to the recorded service start.
BP_INVOCATION='<RECORDED_INVOCATION_ID>'
[[ "$BP_INVOCATION" =~ ^[0-9a-f]{32}$ ]] || false
sudo journalctl -u sztp-client.service -b "_SYSTEMD_INVOCATION_ID=$BP_INVOCATION" --no-pager
```

**After a reboot of an onboarded device** — Confirm this invocation skipped the completed bootstrap. For the requested OS reboot, [continue the checks after reboot](#post-reboot-checks). For the recovery test, [return to 9.2.4](recovery-validation.md#boot-id-check).

| Service state | Next action |
| --- | --- |
| Running | [Follow this invocation](#follow-running-client). `Result=success` and a zero status can appear before exit. |
| Exited | [Skip to the final read](#final-client-read). Verify exit time, result and report. |
| Restarted | Preserve each invocation separately. Record the cause and review it before proceeding. |

<a id="follow-running-client"></a>

**While running only** — Stop following when you know the report status.

```bash
# Follow only this start and report the viewer's exit code separately.
viewer_rc=0
sudo timeout --signal=INT 1800s journalctl -u sztp-client.service -b \
  "_SYSTEMD_INVOCATION_ID=$BP_INVOCATION" -n all -f || viewer_rc=$?
printf 'Journal viewer exit %s\n' "$viewer_rc"
```

Viewer exit `124` means the 30-minute viewing window ended. Record interrupts separately. Investigate other errors. If completion is missing, preserve the attempt and [locate the failure](#failure-handling) without restarting provisioning.

<a id="final-client-read"></a>

**After the service exits** — [Restore the observation shell](#553-identify-the-service-start) if needed. Read the boot and service status again.

```bash
# Check the boot, final service status and invocation ID after viewing the log.
cat /proc/sys/kernel/random/boot_id
sztp_state
```

**Expected result** — Both reads match the saved boot and invocation IDs. Review any change as a separate attempt. Never combine events from different invocations.

<a id="555-confirm-dhcp-selection-and-authentication--disc-01"></a>

#### 5.5.5 Confirm DHCP selection and authentication

**Run on** — BF3 · sudo · private journal for the recorded invocation

Verify the following events in order.

1. `Bootstrap server address discovered via DHCP` reports `protocol=DHCPv4`, `option=143`, the reserved OOB interface and expected endpoint.
2. `bootstrap_server_selected` identifies that same endpoint.
3. The client authenticates to the intended Xverse service with verified TLS and receives the expected delivery.

> [!IMPORTANT]
> DHCPv6 selection or `Using fallback server address` fails the discovery check even when the URL matches. If source evidence is missing, record the result as inconclusive.

<details>
<summary>Why an unset server alone cannot prove DHCPv4 selection</summary>

The [reference client](https://github.com/fl-sztp/sztp-client/blob/0b3fe5e74b02a9067937d06b727fa4b6c03192ac/main.go) tries [DHCPv4 then DHCPv6](https://github.com/fl-sztp/sztp-client/blob/0b3fe5e74b02a9067937d06b727fa4b6c03192ac/discovery.go) for up to ten rounds before it can use a built-in fallback. Omitting `server` enables discovery and leaves that fallback available.

</details>

---

<a id="decide-whether-post-succeeded"></a>

<a id="556-verify-post-completion-and-cleanup--sztp-01"></a>

#### 5.5.6 Verify post completion and cleanup

**Run on** — BF3 · sudo · after post exits

Expect all nine stages in order.

```text
TIME_SYNC → APT → ROUTE → STANDALONE → WORKER → SF_OVS → HUGEPAGES → JOIN → HANDOFF
```

Read the saved summary, selected JSON fields and mount list below. This check cannot test the process lock.

> [!IMPORTANT]
> Use `--status` only if the reviewed post script is still available and the delivery documents this read-only mode. The client can remove its workspace. Never fetch a replacement script or run the payload again to obtain status.

```bash
# Read the post summary to check completion and any reboot request.
sudo cat /var/lib/opi-bnk-onboard/progress.txt
# Check the run ID, each phase and any failed verification in the JSON record.
sudo python3 - <<'PYTHON'
import json
from pathlib import Path
s = json.loads(Path("/var/lib/opi-bnk-onboard/progress.json").read_text())
print("run_id", s["identity"]["run_id"])
for name in "TIME_SYNC APT ROUTE STANDALONE WORKER SF_OVS HUGEPAGES JOIN HANDOFF".split():
    phase = s["phases"].get(name, {})
    print(name, phase.get("status", "MISSING"), phase.get("verification", "-"))
print("result", s.get("result"), "completed_at", s.get("completed_at"))
print("reboot", s.get("reboot"), "handoff_mount_recorded", "handoff_mount" in s)
PYTHON
# Look for a leftover NFS mount even if every phase reports success.
sudo findmnt --list --output TARGET,FSTYPE
```

**Expected result** — The mount listing succeeds and every row below matches. A failed query cannot establish cleanup.

| Check | Required evidence for this attempt |
| --- | --- |
| Post process | Exit 0 or the matching client's explicit successful post result. Preserve failed attempts separately. |
| Progress | Same run ID in both records, all nine stages `DONE`, `RESULT:COMPLETED`, JSON `result` equal to `COMPLETED` and a completion time. No failed verification. A `VERIFICATION:<phase>:PASSED` line is optional after successful rechecking. |
| Cleanup | No recorded `handoff_mount` and no mount at `/run/opi-bnk-onboard/nfs` in the post's mount namespace. An empty directory can remain. |
| Live system | Repeat the [two route and TCP checks](baseline-bf3.md#verify-bf3-paths) without adding a route. Confirm the persistent Netplan route and the 3.5.0 DOCA source and installed packages. On the first pass, compare SFs, OVS and memory [after reading the handoff](#handoff-live-check). |
| Client and server | Check the [saved client status](#client-report-status). Require a completion time for this run and `acknowledged`. Check the server event in [5.6](#confirm-receipt). A pending report blocks acceptance. |

<a id="client-report-status"></a>

**Read the saved client status**

**Run on** — BF3 · sudo · authorized reader of the protected state file

For the tested [client state format](https://github.com/fl-sztp/sztp-client/blob/0b3fe5e74b02a9067937d06b727fa4b6c03192ac/state.go),
this restricted read shows only three fields from the default state file.
Use it only for version 2 with the default path and the DMI product serial.
For other configurations, use the supplier’s read-only check. Never print the report.

```bash
# Show only version, completion time and report status to check delivery.
sudo python3 - <<'PYTHON'
import json
from pathlib import Path
s = json.loads(Path("/var/lib/sztp-client/onboarded.json").read_text())
serial = Path("/sys/class/dmi/id/product_serial").read_text().strip()
if not serial or s["serial_number"] != serial or s["version"] != 2:
    raise SystemExit("Device or state version mismatch")
print(s["version"], s["completed_at"], s["report_status"])
PYTHON
```

For version 2 a valid `pending` record means local completion is saved.
The [matching client](https://github.com/fl-sztp/sztp-client/blob/0b3fe5e74b02a9067937d06b727fa4b6c03192ac/main.go)
can retry reporting without rerunning pre/post. Require `acknowledged` and
the corresponding server record. Missing or older state needs separate
interpretation. This read does not authorize resetting the device.

<a id="post-live-checked"></a>

**Rechecking a completed run** — After checking saved completion, cleanup and current system state, return to [5.6.4](#564-read-the-preparation-record) for the requested OS reboot or [9.2.3](recovery-validation.md#save-client-state) for the recovery test.

**First provisioning** — Confirm that pre succeeded for this invocation. Require a recorded exit time, `inactive (dead)`, `Result=success` and `ExecMainStatus=0` for this reference service invocation. Verify `completed_at` and `report_status=acknowledged` or their documented equivalents. Record the original invocation ID.

> [!WARNING]
> Stop on stale `RUNNING`, `FAILED`, `INCOMPLETE`, conflicting evidence or missing confirmation. Even nine `DONE` stages can hide a failed unmount. Follow [failure handling](#failure-handling).

Continue to 5.6 immediately. If onboarding stops after joining, [verify the cluster](#check-the-cluster-identity) and [revoke the token](#revoke-the-bf3-token) before troubleshooting.

<a id="distinguish-the-states"></a>
<a id="failure-handling"></a>

#### 5.5.7 If the start did not complete

Skip this section when 5.5.6 passed.

For a lost SSH session, reconnect to the verified BF3 and
[resume observation](#553-identify-the-service-start) using the saved boot
and invocation IDs. Do not start a second provisioning attempt.

Use the [client instructions](start-here.md#client-delivery) for the installed version. If the state paths or recovery commands are missing, stop and request them from the client maintainer.

| Observation | Meaning and next action |
| --- | --- |
| Client running | Read the protected logs to see whether it is provisioning or retrying the final report. |
| Local completion, report pending | Check Xverse reachability and the client’s report retry procedure. Retry only the report. Leave completed scripts untouched. |
| Client exit 0 / inactive service | Check completion and reporting status, then verify worker and service separately |
| Nine `DONE` phases | Check [post result and cleanup](#556-verify-post-completion-and-cleanup--sztp-01) before accepting the record |
| `RESULT:COMPLETED` | Verify the successful post exit, client completion, report and cp1 readback separately |
| Node Ready | Check SF/hugepages and F5 prerequisites before deploying TMM |
| TMM Running | Check containers, readiness gates, license and current network conditions, then external HTTP |

First preserve the failed attempt using a new evidence filename. Record the
actual pre/post SHA, generated onboarding run ID and whether any stage ran.
Use the state paths and service name from the [installed client’s instructions](start-here.md#client-delivery).

**Run on** — BF3 · sudo · package root

Compare the service with the post progress file.

```bash
# Compare the client exit status with post progress to locate the failure.
sudo systemctl show sztp-client.service \
  -p ActiveState -p SubState -p Result -p ExecMainCode -p ExecMainStatus -p FragmentPath
sudo cat /var/lib/opi-bnk-onboard/progress.txt
```

A missing progress file leaves prior changes unknown. Do not dump the
unit's environment, credential files or unfiltered logs into an archive.

| Case | Required decision before a retry |
| --- | --- |
| Pre rejected input | Verify post never started, correct the private input/profile, export and compare the new saved pre, record its new SHA, then use the supplied client's retry procedure |
| Post interrupted | Keep progress/logs and the original delivered pair, verify device/cluster/profile identity and token validity, resolve the observed failure, then use the version-matched resume procedure |
| Completion saved, report pending | Confirm completion and pending state using the supplied safe reader, restore Xverse reachability if necessary, use report retry without rerunning pre/post |
| Deliberate new provisioning | Preserve evidence and obtain the allocated reset/reinstall scope, follow the supplier’s reset instructions or start from a fresh BFB installation, issue new cluster inputs where applicable |

Use the retry, reset and status commands supplied with the installed
client. Do not substitute `start` or state-file deletion until that
version's semantics have been confirmed. If an interrupted JOIN now needs
a different token/pre, do not edit the saved progress identity. Record the
incompatibility and prepare a new approved attempt with the client owner.

---

<a id="handoff-01-verify-from-cp1"></a>

<a id="6-verify-cluster-membership-and-the-handoff--handoff-01"></a>

<a id="56-verify-cluster-membership-and-the-handoff--handoff-01"></a>

### 5.6. Verify cluster membership and the handoff

<a id="why-the-handoff-exists"></a>

Before installing dependencies, compare what BF3 recorded with what Kubernetes and Xverse report.

| Where | Evidence | When |
| --- | --- | --- |
| BF3 progress | All nine stages including `HANDOFF` are `DONE`. Post and cleanup succeeded. | 5.5 |
| Client and Xverse | Completion saved and acknowledged for this device | 5.5 and 5.6 |
| NFS record | Eight stages through `JOIN`. The ninth publishes this file. `kubernetes_ready=NOT_CHECKED` is expected. | 5.6 |
| Kubernetes on cp1 | Confirm `bf3` is `Ready` before accepting the handoff. Recheck readiness with both SF resources after installing the device plugin. | 5.6 and [6.2](cluster-deployment.md#624-check-the-live-bf3-node) |

#### 5.6.1 Select the correct handoff file

**Run on** — `cp1` · sudo · package root

1. [Check sudo access](start-here.md#sudo-access).
2. In `private/run.env` set `BP_HANDOFF` to `/mnt/opi-bnk-handoff/<run_id>/<serial>/handoff.json` using the values below. Never select a file by modification time.

| Path segment | Where to find it |
| --- | --- |
| `<run_id>` | Post’s `run_id` from [5.5](#556-verify-post-completion-and-cleanup--sztp-01). `BP_RUN` identifies your test attempt. |
| `<serial>` | The card’s devlink serial (`BP_SERIAL`). The DMI serial is for Xverse registration. |

<a id="check-the-cluster-identity"></a>

#### 5.6.2 Check the cluster identity

**Run on** — `cp1` · sudo · package root

Verify the API address and CA key from step 5.2. Keep the output filters so `kubectl` returns only the server address and public CA certificate.

```bash
# Check the cluster API address before trusting the handoff.
set -euo pipefail
source ./private/run.env
api_server=$(sudo -n kubectl --kubeconfig=/etc/kubernetes/admin.conf config view --minify \
  -o 'jsonpath={.clusters[0].cluster.server}')
printf '%s\n' "$api_server"
test "$api_server" = "https://$BP_API_IP:6443"

# Recompute the CA key hash from the active cluster configuration.
ca_hash=$(
  sudo -n kubectl --kubeconfig=/etc/kubernetes/admin.conf config view --minify --flatten \
    -o 'jsonpath={.clusters[0].cluster.certificate-authority-data}' --raw |
    base64 --decode |
    openssl x509 -pubkey -noout |
    openssl pkey -pubin -outform DER |
    sha256sum | awk '{print $1}'
)
# Reject a CA key mismatch even if the API address matches.
printf 'sha256:%s\n' "$ca_hash"
test "sha256:$ca_hash" = "$BP_CA_HASH"
```

**Expected result** — The first line reads `https://<BP_API_IP>:6443`. The second matches the full `BP_CA_HASH` from [5.2](#521-calculate-the-ca-public-key-hash).

Record the exit codes and comparison results. Stop on any error, missing field or mismatch. Repeat the checks after reconnecting or changing cluster context.

<a id="revoke-the-bf3-token"></a>
<a id="confirm-the-join-and-revoke-the-bf3-token"></a>

#### 5.6.3 Confirm the join and revoke the BF3 token

**Run on** — `cp1` · sudo · same verified cluster

1. Inspect the nodes with `sudo kubectl --kubeconfig=/etc/kubernetes/admin.conf get nodes -o wide -L kubernetes.io/hostname`.
2. Require `k8s-cp1`, `k8s-worker1` and `bf3`. Each `HOSTNAME` must match `NAME`. Compare the `bf3` InternalIP with `BP_BF3_IP` and keep the result for the handoff comparison. Stop on any mismatch.
3. After the join, revoke only the BF3 token using `sudo kubeadm token delete '<PUBLIC_TOKEN_ID>'` with the [public ID from 5.2](#523-record-the-public-id-and-expiry).
4. Record the ID and confirmed revocation separately from `worker1`. Follow the retention policy and remove only `private/bf3-token-$BP_RUN.txt`.

**Expected result** — BF3 has joined the intended cluster and its token is revoked. Do not wait for `Ready` or the Xverse dashboard to refresh before revoking it.

<a id="557-confirm-receipt-in-xverse"></a>
<a id="confirm-receipt"></a>

##### Confirm receipt in Xverse

**Run on** — Xverse web interface · authorized operator

Open this device’s **Recent Bootstrap Logs**. Check `post-script-complete` and `bootstrap-complete` against the original client run. Reload the dashboard if it still shows `Waiting`. Stop unless the device is `Operational` and the client saved the acknowledgement.

**If post reported `REBOOT:REQUIRED`**, complete the following check. Otherwise continue to 5.6.4.

**Run on** — BF3 Arm OS · sudo · only for the requested OS reboot

Record the current boot ID and keep the original post run ID. After acknowledgement, reboot only BF3 once with `sudo systemctl reboot`. This reboot is separate from the first start and the service test in step 9.

Confirm the boot ID changed. Use the [service state and journal](#read-current-service-state) for the new invocation to verify that bootstrap was skipped.

<a id="post-reboot-checks"></a>

**After the OS reboot** — Verify 64 KiB kernel pages with `getconf PAGESIZE` (expect `65536`). Repeat the [live checks](#556-verify-post-completion-and-cleanup--sztp-01), including the routes and DOCA release. Continue to 5.6.4 without issuing another reboot.

---

<a id="read-the-preparation-record"></a>

#### 5.6.4 Read the preparation record

**Run on** — `cp1` · sudo · same verified cluster

After reconnecting, repeat [only the cluster identity check](#check-the-cluster-identity). Use the current BF3 boot ID from `/proc/sys/kernel/random/boot_id` even if post did not request a reboot.

```bash
# Reject a stale Ready result from an earlier BF3 boot.
k() { sudo -n kubectl --kubeconfig=/etc/kubernetes/admin.conf "$@"; }
k wait --for=jsonpath='{.status.nodeInfo.bootID}'='<CURRENT_BF3_BOOT_ID>' node/bf3 --timeout=90s
# Wait for the new node to become usable before accepting its handoff.
k wait --for=condition=Ready nodes --all --timeout=120s
k get nodes -o wide -L kubernetes.io/hostname
```

**Expected result** — The current boot matches. The same three nodes are `Ready` with the names, addresses and labels verified in 5.6.3. Stop on a timeout or mismatch.

> [!WARNING]
> If the mount point already exists, stop and inspect it with the operator. Never mount over unknown local data or another filesystem.

```bash
# Mount the handoff share read-only so verification cannot alter the record.
sudo test ! -e /mnt/opi-bnk-handoff
sudo install -d -m 0755 /mnt/opi-bnk-handoff
sudo mount -t nfs -o vers=4.2,proto=tcp,ro "$BP_HANDOFF_SOURCE" /mnt/opi-bnk-handoff
findmnt --target /mnt/opi-bnk-handoff --output SOURCE,TARGET,FSTYPE,OPTIONS
```

**Expected result** — The source is the approved export, the target is `/mnt/opi-bnk-handoff`, the type is `nfs4` and the options include `ro`.

Keep the formatted `handoff.json` output private. You will need the original post `run_id` and both SF mappings in [step 6](cluster-deployment.md#lock-the-sf-inputs-from-this-handoff) and [step 9](recovery-validation.md#93-check-live-sfs-ovs-and-hugepages-on-bf3).

```bash
# Reject links and nonregular files before formatting the JSON for review.
sudo -n test -f "$BP_HANDOFF"
sudo -n test ! -L "$BP_HANDOFF"
sudo -n cat "$BP_HANDOFF" | python3 -m json.tool
```

Compare every row against the approved profile and this BF3 run. Valid JSON alone cannot prove a match.

| Fields | Required result |
| --- | --- |
| `run_id`, `device.serial`, `device.psid` | Match the post run ID, `BP_SERIAL` and `BP_PSID` respectively. |
| `schema_version`, `profile_id`, `script_version` | Schema `1.1`, profile `opi-bnk-bf3-doca35-small` and the post version from the [reviewed pair](#532-verify-the-saved-scripts) for this run. |
| `packages`, `observed_baseline.packages` | Check the final `packages` against the [reference versions](bom.md#bluefield-3-and-sztp). The baseline records the versions before updates. |
| `node.name`, `node.management_ip` | Require `bf3` for both `node.name` and `BP_NODE`. Match the management IP to `BP_BF3_IP`. |
| `cluster.endpoint`, `cluster.ca_hash` | Match `<BP_API_IP>:6443` and `BP_CA_HASH`. |
| `validation` | `local` is `PASS` and `kubernetes_ready` is `NOT_CHECKED`. All eight phases from `TIME_SYNC` through `JOIN` are `DONE`. Confirm the ninth phase, `HANDOFF`, in the BF3 progress record. |
| `hugepages` | Size 2048 KiB, desired count 2048 and observed count at least 2048. |
| `ports` | Exactly two entries with distinct `pf_bdf` and MAC values. External is PF 0, internal is PF 1. Both use `sf_number` 1 and have a nonempty `representor` and `ovs_bridge`. |

**Save for step 6** — Record each port’s `role`, `pf_bdf`, `sf_number`, `mac`, `representor` and `ovs_bridge` for [SF input preparation](cluster-deployment.md#lock-the-sf-inputs-from-this-handoff).

> [!IMPORTANT]
> The internal PF’s bridge describes the physical port. Its **SF1 representor** must remain detached from OVS bridges.

#### 5.6.5 Release the read-only export

**Run on** — `cp1` · sudo · after reading the record

If a check stopped the shell, reconnect and verify the mount before unmounting. Keep the shared file and private evidence. Resolve any failed check before continuing.

```bash
# Release the read-only share after reviewing the handoff.
sudo -n umount /mnt/opi-bnk-handoff
sudo -n rmdir /mnt/opi-bnk-handoff
```

**Expected result** — The export is unmounted and the local mount directory has been removed.

<a id="handoff-live-check"></a>

#### 5.6.6 Compare the record with the live BF3

**Run on** — BF3 · sudo · package root

> [!WARNING]
> Do not reboot BF3.

Create a separate directory for the handoff evidence. Check Kubernetes resource allocation later in step 6.2.4.

```bash
# Keep step 5 handoff evidence separate from the later reboot samples.
set -euo pipefail
set -C
source ./private/run.env
BP_EVIDENCE="$PWD/private/handoff-$BP_RUN"
mkdir -m 700 "$BP_EVIDENCE"
BP_PHASE=handoff
```

[Check sudo access](start-here.md#sudo-access). Compare live state and persistent SF settings with the record `cp1` just read.

```bash
# Select the right phase and save the expected SF mapping from the handoff.
[[ "$BP_PHASE" = handoff || "$BP_PHASE" = before || "$BP_PHASE" = after ]] || false
timeout 10s sudo -n cat /var/lib/opi-bnk-onboard/handoff.json \
  > "$BP_EVIDENCE/handoff.$BP_PHASE.json"
# Capture live ports, bridge membership and interface errors for comparison.
timeout 15s sudo -n devlink -j port show \
  > "$BP_EVIDENCE/sf-live.$BP_PHASE.json"
timeout 15s sudo -n ovs-vsctl --timeout=10 show \
  > "$BP_EVIDENCE/ovs-topology.$BP_PHASE.txt"
timeout 15s sudo -n ovs-vsctl --timeout=10 --format=json --columns=name,ofport,error list Interface \
  > "$BP_EVIDENCE/ovs-interfaces.$BP_PHASE.json"
# Save the persistent SF settings and hash to detect changes after reboot.
timeout 10s sudo -n cat /etc/mellanox/mlnx-sf.conf \
  > "$BP_EVIDENCE/sf-config.$BP_PHASE.txt"
timeout 10s sudo -n sha256sum /etc/mellanox/mlnx-sf.conf \
  > "$BP_EVIDENCE/sf-config-sha.$BP_PHASE.txt"
# Check how many 2 MiB pages remain allocated for TMM.
timeout 10s cat /sys/kernel/mm/hugepages/hugepages-2048kB/nr_hugepages \
  > "$BP_EVIDENCE/hugepages.$BP_PHASE.txt"
```

Every read must return RC 0 without timing out. Record the following comparison
against this run's verified handoff `ports` entries. Do not assume a previous
boot's SF1 representor name remains current.

| Observation | Required result |
| --- | --- |
| Live SF1 | Exactly one controller-0 `pcisf` with `sfnum=1` under each handoff `pf_bdf`, matching `mac`, function `state=active`, `opstate=attached` and a nonempty `netdev` |
| Persistent SF1 | `/etc/mellanox/mlnx-sf.conf` contains the expected BDF/SF1/MAC creation entry for each port |
| Physical and SF0 ports | Each handoff `physical_netdev` and `sf0_representor` remains on that port's expected `ovs_bridge` |
| External SF1 | Its current live `netdev` is on the expected external bridge, with positive `ofport` and empty `error` in the Interface table |
| Internal SF1 | Its current live `netdev` is absent from every OVS bridge, including interfaces in bonded ports. A query error is inconclusive |
| Hugepages | At least 2048 pages of 2048 KiB in the size-specific sysfs pool, totalling at least 4 GiB |
| Handoff identity | Run, payload, BDF/SF/MAC and expected bridge mapping match the record verified by cp1 |

The default hugepage size in `/proc/meminfo` can refer to another pool. Check the persistent GRUB configuration as well.

A missing SF endpoint from the root network namespace alone is not a
failure, because TMM can own that endpoint in its network namespace.
The devlink SF and OVS representor observations above are still required.
Record any failed comparison before considering a corrective change.

<a id="handoff-resume"></a>

**Expected result** — The device, cluster and InternalIP match the handoff. Both live SFs, OVS and hugepages match. The read-only export is unmounted.

---

## Verify

- [ ] On first start, the client [found Xverse through DHCPv4 option 143](#555-confirm-dhcp-selection-and-authentication--disc-01) and authenticated.
- [ ] Pre succeeded. [Post completed all nine stages and cleaned up](#556-verify-post-completion-and-cleanup--sztp-01).
- [ ] Xverse shows `Operational` and the client received the completion acknowledgement.
- [ ] All three nodes are `Ready` in the intended cluster. The BF3 join token is revoked.
- [ ] The [handoff](#564-read-the-preparation-record) matches this run, cluster and live BF3. The read-only share is unmounted.


---

[↑ Top](#5-onboard-bluefield-3-with-sztp) · [Overview](README.md) · [All steps](README.md#prepare-the-environment) · [References](README.md#references) · [← Previous](baseline-bf3.md) · [Next → 6. Install cluster dependencies](cluster-deployment.md)
