<a id="9-verify-reboot-and-lease-recovery"></a>

# 9. Verify BF3 reboot recovery

**Step 9 of 9** · [Overview](README.md) · [All steps](README.md#prepare-the-environment) · [References](README.md#references) · [← Previous](validation.md) · [Test results →](reference-run.md#results-and-deviations)

Reboot BF3 once and verify that the service recovers within 900 seconds without repeating onboarding or repairing the DPU.

<a id="prerequisites"></a>

## Before you begin

- [The HTTP test](validation.md#verify), [the node checks](cluster-deployment.md#624-check-the-live-bf3-node) and [the F5 checks](f5-deployment.md#verify) passed. Keep `cp1`, `worker1`, NFS and `tgen` running.
- Confirm permission to reboot BF3 and choose one sender. Keep `tgen` on the same boot for both timing markers.

<a id="procedure"></a>

## In this step

| Start here | Where you work | What you finish |
| --- | --- | --- |
| [9.1 · Shells](#91-restore-the-run-environment) | `cp1`, BF3 and `tgen` | Restore the original evidence paths and bounded reads. |
| [9.2 · State](#92-save-client-node-and-service-state--boot-01) | BF3 ↔ `cp1` | Capture the client, node and service for one phase. |
| [9.3 · Live BF3](#93-check-live-sfs-ovs-and-hugepages-on-bf3) | BF3 | Compare both SFs, OVS and the hugepage pool. |
| [9.4 · Traffic](#94-verify-live-traffic-resources-on-cp1) | `cp1` | Match the live resources and choose the correct return path. |
| [9.5 · Reboot](#95-start-timing-and-reboot-bf3-once) | `tgen` → `cp1` → `tgen` → sender | Start timing and send exactly one reboot request. |
| [9.6 · Recovery](#96-verify-recovery-and-measure-the-upper-bound) | BF3 ↔ `cp1` ↔ `tgen` | Repeat the checks, verify HTTP and measure the upper bound. |

[Expected results](#verify)

> [!IMPORTANT]
> **Before reboot** — Follow 9.1–9.5 once.
>
> **After reboot** — Start in [9.6](#96-verify-recovery-and-measure-the-upper-bound). Repeat only the linked checks. Keep the original deadline and skip 9.5.

---

<a id="1-restore-the-run-environment"></a>

### 9.1. Restore the run environment

#### 9.1.1 Restore the original evidence directories

**Run on** — `cp1`, BF3 and `tgen` · operator · package root

Use the directories created in [step 8](validation.md#81-prepare-evidence-on-each-machine--http-01). In each new shell, start in the package root. Use sudo for privileged reads on `cp1` and BF3.

```bash
# Keep recovery evidence private and prevent overwriting earlier samples.
set -euo pipefail
set -C
export LC_ALL=C
umask 077
# Reopen the original run directory so both phases can be compared.
source ./private/run.env
BP_EVIDENCE="$PWD/private/runs/$BP_RUN"
test -d "$BP_EVIDENCE"
```

**Expected result** — Each machine uses its original run directory.

| Machine | Keep here |
| --- | --- |
| `cp1` | `cp1.deadline` limits cluster waits. Set it once in 9.5.2. |
| `tgen` | `reboot.start` and `reboot.finish` measure total recovery time on this host and boot. |
| BF3 | Keep snapshots for `before` and `after` under the same `BP_EVIDENCE` path. |
| `cp1` and `tgen` | Locate the [accepted `before` sample](validation.md#accepted-sample) on both machines. Verify its directory and both hashes before rebooting. |

#### 9.1.2 Define the time limits for cluster reads

**Run on** — `cp1` · sudo · same package-root shell

Define both functions now
and again after reconnecting. Then select the phase.

- `k` limits each Kubernetes read to 30 seconds.
- `bp_wait` waits for a condition. After reboot, it shortens each wait to fit the [original deadline](#arm-recovery-limit). Never reset that deadline.

```bash
# Read the original CWC certificates from the package root during recovery.
BP_CWC_DIR="$PWD/artifacts/f5/private/cwc"
# Clear the previous phase and cap each cluster read at 30 seconds.
BP_PHASE=''
k() {
  timeout 30s sudo -n kubectl --kubeconfig=/etc/kubernetes/admin.conf "$@"
}
# Define a wait that shares the recovery deadline across all checks.
bp_wait() {
  local limit=$1 deadline now left
  shift
  [[ "$BP_PHASE" = before || "$BP_PHASE" = after ]] || return 1
  # After reboot, use only the time left on the original cp1 clock.
  if [[ "$BP_PHASE" = after ]]
  then
    read -r deadline < "$BP_EVIDENCE/cp1.deadline" || return 1
    [[ "$deadline" =~ ^[0-9]+$ ]] || return 1
    now=$(cut -d. -f1 /proc/uptime) || return 1
    left=$((deadline - now))
    (( left > 0 )) || return 1
    if (( left < limit ))
    then
      limit=$left
    fi
  fi
  # Bound both the command and the Kubernetes wait by the shorter limit.
  timeout "$limit" sudo -n kubectl --kubeconfig=/etc/kubernetes/admin.conf \
    wait "$@" --timeout="$limit"s
}
```

[Check sudo access](start-here.md#sudo-access) separately on `cp1` and BF3 before privileged reads and after reconnecting.
For formal tests, keep [protected evidence](reference-run.md#evidence-for-formal-tests). A failed read or timeout stops the current test. Preserve partial
files.

> [!NOTE]
> **After reboot** — Return to [9.6 to select the new phase](#select-after-boot) before collecting state.

---

<a id="boot-01-and-lease-01-procedure"></a>
<a id="boot-01-procedure"></a>
<a id="save-the-before-state"></a>

<a id="2-save-client-node-and-service-state--boot-01"></a>

<a id="92-save-client-node-and-service-state--boot-01"></a>

### 9.2. Save client, node and service state

#### 9.2.1 Select the capture phase

**Run on** — BF3 and `cp1` · operator · one shell per machine

Select the same phase on both.

| Pass | Sections to follow | Where to continue |
| --- | --- | --- |
| `before` | 9.2 → 9.3 → 9.4 | [9.5 · Request one reboot](#95-start-timing-and-reboot-bf3-once) |
| `after` | 9.6 → repeat 9.2–9.4 with `after` | [9.6 · Compare boot IDs](#compare-boot-pair). Skip 9.5. |

**After reboot** — [Select `after` in 9.6](#select-after-boot) and [skip to the shared checks](#capture-selected-state).

**Before reboot only** — Select `before` on both machines once.

```bash
# Label the original state so it stays separate from the recovery sample.
BP_PHASE=before
```

#### 9.2.2 Check the run and phase on both machines

<a id="capture-selected-state"></a>

**Run on** — BF3 and `cp1` · original package-root shells

Compare the printed run ID and phase on both terminals.
Stop if the requested phase differs or this sample already exists. Keep `set -C` enabled.

```bash
# Confirm the selected run and phase before capturing any state.
[[ "$BP_PHASE" = before || "$BP_PHASE" = after ]] || false
printf 'Run %s, state %s\n' "$BP_RUN" "$BP_PHASE"
# Require earlier evidence on this machine before taking the recovery sample.
if [[ "$BP_PHASE" = after ]]
then
  [[ -s "$BP_EVIDENCE/boot.before.txt" || -s "$BP_EVIDENCE/node.before.json" ]] || false
fi
# Stop if this phase already has a boot or node snapshot.
test ! -e "$BP_EVIDENCE/boot.$BP_PHASE.txt"
test ! -e "$BP_EVIDENCE/node.$BP_PHASE.json"
date -u
```

#### 9.2.3 Match the client to the completed run

**Run on** — BF3 · sudo · original capture shell

Read the post progress file directly. Confirm the run ID,
nine DONE entries, `RESULT:COMPLETED` and the reboot marker. Repeat the
[post result and cleanup checks](onboarding.md#556-verify-post-completion-and-cleanup--sztp-01)
with no failed verification or remaining mount. The original boot ID in the
post record can differ from the current kernel boot ID. Check the management address and
API route against the profile.

<a id="save-client-state"></a>

```bash
# Save BF3's boot ID and post progress to distinguish recovery from a new run.
timeout 10s cat /proc/sys/kernel/random/boot_id \
  > "$BP_EVIDENCE/boot.$BP_PHASE.txt"
timeout 15s sudo -n cat /var/lib/opi-bnk-onboard/progress.txt \
  > "$BP_EVIDENCE/post.$BP_PHASE.txt"
# Record the management address and API route to catch changes across boots.
timeout 10s ip -j -4 address show dev "$BP_OOB" \
  > "$BP_EVIDENCE/address.$BP_PHASE.json"
timeout 10s ip -j -4 route get "$BP_API_IP" \
  > "$BP_EVIDENCE/route.$BP_PHASE.json"
```

Read the [saved client status](onboarding.md#client-report-status) on both boots.
Record the configuration and state paths. Require the same completion time and
`acknowledged`. **Stop if you cannot check client status safely.** Post progress
alone cannot establish client completion.
Retain the run ID, all nine DONE phases and delivered pre/post fingerprints.

| Sample | Next check |
| --- | --- |
| `before` | [Continue on cp1](#check-both-samples). Skip the two boot ID checks below. |
| `after` | On BF3, [read the service state for this boot](onboarding.md#read-current-service-state) and [check its journal](onboarding.md#read-invocation-journal). Confirm the same completed run and a skipped bootstrap. Return to [9.2.4](#boot-id-check). |

<a id="boot-id-check"></a>

#### 9.2.4 After reboot only · confirm the new boot on both machines

**Run on** — BF3 · sudo · same capture shell

Compare the two boot IDs. Give `cp1` the new ID only if it changed.

```bash
# Prove BF3 rebooted before passing its new boot ID to cp1.
test "$(cat "$BP_EVIDENCE/boot.before.txt")" != "$(cat "$BP_EVIDENCE/boot.after.txt")"
cat "$BP_EVIDENCE/boot.after.txt"
```

**Run on** — `cp1` · sudo · original capture shell

Replace `<NEW_BF3_BOOT_ID>` with the ID from BF3. Wait until Kubernetes reports this ID before accepting `Ready`.

```bash
# Wait for the new boot ID so a stale Ready node cannot pass the test.
[[ "$BP_PHASE" = after ]] || false
BP_NEW_BOOT='<NEW_BF3_BOOT_ID>'
[[ "$BP_NEW_BOOT" =~ ^[0-9a-f-]{36}$ ]] || false
bp_wait 180 "node/$BP_NODE" --for="jsonpath={.status.nodeInfo.bootID}=$BP_NEW_BOOT"
```

#### 9.2.5 Wait for the node and service in this phase

**Run on** — `cp1` · sudo · original capture shell

<a id="check-both-samples"></a>

Wait for the node, both SF resources,
license, CNE instance, TMM and DSSM before taking the final snapshots. Keep earlier
observations separate. A replacement TMM must become ready within the same budget.

```bash
# Require a Ready node and both SFs in capacity and allocatable resources.
bp_wait 180 "node/$BP_NODE" --for=condition=Ready
for map in capacity allocatable
do
  for sf in bf3_p0_sf bf3_p1_sf
  do
    bp_wait 60 "node/$BP_NODE" --for="jsonpath={.status.$map.nvidia\\.com/$sf}=1"
  done
done
# Wait for licensing, the F5 instance and TMM to be usable together.
bp_wait 300 licenses.k8s.f5net.com/f5-cne-cluster-license -n f5-cne-core \
  --for='jsonpath={.status.state}=Active'
bp_wait 480 cneinstance/f5-bnk-instance -n f5-bnk-instance --for=condition=Available
bp_wait 300 pods -n f5-bnk-instance -l app=f5-tmm --for=condition=Ready
# Check that both DSSM groups have all three replicas ready.
for group in f5-dssm-db f5-dssm-sentinel
do
  bp_wait 300 "statefulset/$group" -n f5-bnk-instance --for='jsonpath={.status.readyReplicas}=3'
done
```

#### 9.2.6 Compare the node and F5 without changing the cluster

**Run on** — `cp1` · sudo · current capture shell. After reboot, keep the original deadline.

Follow this path once per phase. Keep the current `cp1` shell open. Stop on any mismatch.

1. [Compare the live node fields](cluster-deployment.md#live-node-fields) with the handoff and approved SF inputs.
2. [Read the F5 state](f5-deployment.md#service-snapshot) through certificate validity. Skip installation and activation.
3. [Save the cluster snapshot](#final-cluster-snapshot) below. Run the snapshot block once for this phase.

#### 9.2.7 Save the cluster snapshot

**Run on** — `cp1` · sudo · original capture shell

<a id="final-cluster-snapshot"></a>

Check the saved node JSON again for the selected boot and required fields.

```bash
# Save node and pod state to compare TMM placement and readiness across boots.
timeout 30s sudo -n kubectl --kubeconfig=/etc/kubernetes/admin.conf get node "$BP_NODE" -o json \
  > "$BP_EVIDENCE/node.$BP_PHASE.json"
timeout 30s sudo -n kubectl --kubeconfig=/etc/kubernetes/admin.conf get pods -n f5-bnk-instance \
  -o 'jsonpath={range .items[*]}{.metadata.name}{" "}{.spec.nodeName}{" "}{.spec.readinessGates}{" "}{.status}{"\n"}{end}' \
  > "$BP_EVIDENCE/f5-pods.$BP_PHASE.txt"
# Record the instance generation and conditions to detect stale status.
timeout 30s sudo -n kubectl --kubeconfig=/etc/kubernetes/admin.conf get cneinstances -n f5-bnk-instance \
  -o 'jsonpath={range .items[*]}{.metadata.name}{" generation="}{.metadata.generation}{" "}{.status}{"\n"}{end}' \
  > "$BP_EVIDENCE/f5-conditions.$BP_PHASE.txt"
# Save only the license state to avoid copying credentials into evidence.
timeout 30s sudo -n kubectl --kubeconfig=/etc/kubernetes/admin.conf get licenses.k8s.f5net.com \
  f5-cne-cluster-license -n f5-cne-core \
  -o 'jsonpath={.status.state}{"\n"}' > "$BP_EVIDENCE/license.$BP_PHASE.txt"
```

**Expected result** — Completion and run ID match the handoff. Save the TMM
imageID, four ready containers, both configured and true readiness gates and
both DSSM groups at 3/3. Continue to the [live BF3 checks](#compare-live-bf3-state), then [cp1 traffic checks](#94-verify-live-traffic-resources-on-cp1) for the same phase.

---

<a id="capture-live-sfovs-and-hugepages-on-bf3"></a>

<a id="3-check-live-sfs-ovs-and-hugepages-on-bf3"></a>

### 9.3. Check live SFs, OVS and hugepages on BF3

<a id="compare-live-bf3-state"></a>
<a id="932-compare-the-live-bf3-state"></a>

**Run on** — BF3 · [check sudo access](start-here.md#sudo-access) · keep the selected phase (`before` or `after`)

Compare live state and persistent SF settings with this attempt's handoff.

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

**Expected result** — Every read returns RC 0 without timing out. Record the following comparison
against this run's verified handoff `ports` entries. Do not assume a previous
boot's SF1 representor name remains current.

| Observation | Required for every sample |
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

Verify the node allocation in both samples. After reboot, compare live page counts, handoff identity and the persistent SF configuration SHA with the baseline. Continue to 9.4.

---

<a id="capture-live-traffic-resource-conditions-on-cp1"></a>

<a id="4-verify-live-traffic-resources-on-cp1"></a>

### 9.4. Verify live traffic resources on cp1

**Run on** — cp1 · sudo · original capture shell at the package root

Keep the selected phase. Match these resource names to your [adapted manifests](baseline.md#reference-b--files-that-must-change-together).

```bash
# Record the controller and external network for this recovery phase.
[[ "$BP_PHASE" = before || "$BP_PHASE" = after ]] || false
timeout 30s sudo -n kubectl --kubeconfig=/etc/kubernetes/admin.conf get gatewayclass opi-bnk -o json \
  > "$BP_EVIDENCE/gatewayclass.$BP_PHASE.json"
timeout 30s sudo -n kubectl --kubeconfig=/etc/kubernetes/admin.conf get infra.gateway.k8s.f5.com \
  opi-bnk -n f5-bnk-instance -o json \
  > "$BP_EVIDENCE/infra.$BP_PHASE.json"
# Save the gateway settings and listener to verify the published address.
timeout 30s sudo -n kubectl --kubeconfig=/etc/kubernetes/admin.conf get gatewaysettings.gateway.k8s.f5.com \
  opi-bnk-http -n "$BP_APP_NAMESPACE" -o json \
  > "$BP_EVIDENCE/gatewaysettings.$BP_PHASE.json"
timeout 30s sudo -n kubectl --kubeconfig=/etc/kubernetes/admin.conf get gateway.gateway.networking.k8s.io \
  opi-bnk-http -n "$BP_APP_NAMESPACE" -o json \
  > "$BP_EVIDENCE/gateway.$BP_PHASE.json"
# Capture the route to check that it still points to the intended service.
timeout 30s sudo -n kubectl --kubeconfig=/etc/kubernetes/admin.conf get httproute.gateway.networking.k8s.io \
  agnhost -n "$BP_APP_NAMESPACE" -o json \
  > "$BP_EVIDENCE/httproute.$BP_PHASE.json"
```

**Expected result** — Each read succeeds within its timeout. Verify every
[current traffic condition](f5-deployment.md#traffic-conditions) including
generation, listener and HTTPRoute parent. Record each verdict. Missing or
stale conditions fail. A different API contract requires a reviewed profile.

> [!IMPORTANT]
> **After reboot** — [Return to the state comparison](#compare-boot-pair).

**Before reboot** — Continue to [9.5](#time-the-reboot).

---

<a id="time-the-reboot"></a>

<a id="5-start-timing-and-reboot-bf3-once"></a>

### 9.5. Start timing and reboot BF3 once

**Read the return path before starting the clock.** Keep these links open. The 900 seconds include sending the request, waiting for BF3, verifying the service and completing the final HTTP comparison.

| Order | Machine | Destination |
| --- | --- | --- |
| 1 | `tgen`, cp1 and one sender | Verify echo, arm the deadline, mark the start and send one reboot request below. |
| 2 | BF3 and cp1 | [Restore the shells](#96-verify-recovery-and-measure-the-upper-bound), select `after` and [capture state](#capture-selected-state). |
| 3 | BF3 → cp1 | [SFs and memory](#compare-live-bf3-state) → [traffic](#94-verify-live-traffic-resources-on-cp1) → [compare boot IDs on BF3](#compare-boot-pair). Skip the reboot request on this pass. |
| 4 | cp1 → `tgen` → cp1 | [Select HTTP after recovery](#http-after). Export fresh identities, run the full sample and check TMM again. |
| 5 | `tgen` | [Record finish time](#finish-recovery) on the original boot. |

#### 9.5.1 Check the VIP before starting the timer

**Run on** — `tgen` · test operator · timing shell with the profile and evidence path restored

Confirm the HTTP test passed and recheck the external echo immediately before timing.

```bash
# Stop before reusing timing markers from another attempt.
test ! -e "$BP_EVIDENCE/reboot.start"
test ! -e "$BP_EVIDENCE/reboot.finish"
# Confirm the VIP returns the exact recovery message before starting the timer.
echo_code=$(curl --disable --silent --show-error --noproxy '*' \
  --interface "$BP_TEST_INTERFACE" --connect-timeout 3 --max-time 5 \
  --output "$BP_EVIDENCE/echo.before" --write-out '%{http_code}' \
  "http://$BP_VIP/echo?msg=bnk-recovery")
test "$echo_code" = 200
printf '%s' bnk-recovery | cmp - "$BP_EVIDENCE/echo.before"
```

**Expected result** — The VIP returns HTTP 200 with the exact body `bnk-recovery`. Stop before reboot if either check fails.

Confirm BF3 identity, trusted SSH host key, non-interactive sudo and
**separate reboot authorization** on the chosen [management path](start-here.md#working-directories-transfers-and-failure-handling).
Choose one sender. If using a management host, set `BP_EVIDENCE` there to a fresh protected directory and verify its BF3 destination. Stop on any uncertainty.

#### 9.5.2 Set the cluster deadline once

<a id="arm-recovery-limit"></a>

**Run on** — `cp1` · original shell

Set a single deadline for the Kubernetes waits
just before starting the timer on `tgen`. Keep `cp1` running. Stop if the deadline
expires. Never replace the file or extend the deadline.

The two timestamps on `tgen` determine the final verdict.

```bash
# Set one 900-second deadline on cp1 so later waits share the same budget.
[[ "$BP_PHASE" = before ]] || false
cp1_up=$(cut -d. -f1 /proc/uptime)
printf '%s\n' "$((cp1_up + 900))" > "$BP_EVIDENCE/cp1.deadline"
```

#### 9.5.3 Record the start on tgen

**Run on** — `tgen` · timing shell

Record the start immediately before the single request. Keep both timing markers on this tgen boot.

```bash
# Record the tgen host, boot and both clocks just before requesting the reboot.
printf '%s %s %s %s\n' "$(hostname)" "$(cat /proc/sys/kernel/random/boot_id)" \
  "$(date +%s.%N)" "$(cut -d' ' -f1 /proc/uptime)" > "$BP_EVIDENCE/reboot.start"
```

#### 9.5.4 Send one request to BF3

**Run on** — Selected sender only · `tgen` or verified management host · SSH to BF3 with non-interactive sudo

> [!WARNING]
> Send this request once. An SSH disconnect or timeout is inconclusive. Verify the BF3 boot ID independently before deciding what happened.

```bash
# Send one reboot request and save the SSH result for the boot ID check.
rc=0
# Keep SSH from reading the next command when Bash reads this block from stdin.
timeout 30s ssh -n -o BatchMode=yes -o StrictHostKeyChecking=yes -o ConnectTimeout=8 \
  bp-bf3 sudo -n systemctl reboot > "$BP_EVIDENCE/reboot.out" 2> "$BP_EVIDENCE/reboot.err" || rc=$?
printf '%s\n' "$rc" | tee "$BP_EVIDENCE/reboot.rc"
```

**Expected result** — The sender recorded one request and its SSH exit code. A changed BF3 boot ID in [9.6](#96-verify-recovery-and-measure-the-upper-bound) confirms the reboot. Never resend the command merely to obtain exit code zero. An onboarding reboot belongs to a separate phase.

---

<a id="verify-the-after-state-and-recovery-bound"></a>

<a id="6-verify-recovery-and-measure-the-upper-bound"></a>

### 9.6. Verify recovery and measure the upper bound

#### 9.6.1 Collect the after sample

**Run on** — BF3 and cp1 · sudo · package root

[Restore the shells](#91-restore-the-run-environment) after reconnecting. Preserve `cp1.deadline` and the start marker on `tgen`. Resume at row 2 of the [return table](#95-start-timing-and-reboot-bf3-once).

<a id="select-after-boot"></a>

Set `after` on BF3 and `cp1` **after** restoring the functions. The function setup in 9.1.2 clears `BP_PHASE`.

```bash
# Label the new state separately to preserve the pre-reboot snapshot.
BP_PHASE=after
```

> [!IMPORTANT]
> [Capture the new state in 9.2](#capture-selected-state) → verify the new boot ID, node and F5 → complete 9.3 and 9.4 → [return here](#compare-boot-pair). **Skip the reboot request in 9.5.**

#### 9.6.2 Compare the two boots on BF3

<a id="compare-boot-pair"></a>

**Run on** — BF3 · original capture directory

Compare both valid boot UUIDs and require a change.

```bash
# Validate both IDs and require a different BF3 boot.
for phase in before after
do
  grep -Ex '[0-9a-f]{8}(-[0-9a-f]{4}){3}-[0-9a-f]{12}' "$BP_EVIDENCE/boot.$phase.txt"
done
test "$(cat "$BP_EVIDENCE/boot.before.txt")" != "$(cat "$BP_EVIDENCE/boot.after.txt")"
# Confirm the persistent SF configuration survived the reboot unchanged.
cmp "$BP_EVIDENCE/sf-config-sha.before.txt" "$BP_EVIDENCE/sf-config-sha.after.txt"
```

Verify client completion and payload identity, bootstrap skip, nine DONE
phases, completed result, clean NFS state, management address and route. Repeat the node and F5 checks.

#### 9.6.3 Repeat HTTP with fresh identities

<a id="http-after"></a>

**Run on** — cp1 and tgen · original package-root shells

Select `after` on both machines. In 8.2 use the [accepted `before` directory](validation.md#accepted-sample), even if it is a retry directory. Match the original run ID and both file hashes on `cp1` and `tgen`. Stop on missing or conflicting evidence.

```bash
# Select a fresh HTTP sample to test the recovered service.
BP_PHASE=after
```

[Check the directory and export fresh identities](validation.md#check-http-phase) on `cp1` and `tgen`. Run the [full sample on `tgen`](validation.md#83-test-the-vip-from-tgen) and [recheck TMM on `cp1`](validation.md#84-recheck-the-tmm-identity). On success, [record the finish immediately](#finish-recovery) on `tgen`.

#### 9.6.4 Record the finish and check the 900-second limit

<a id="finish-recovery"></a>

**Run on** — `tgen` · original timing shell · same host and boot as the start marker

Record the finish time once, after all checks pass. Use `tgen` uptime for the 900-second limit and compare it with wall time. Each marker records host, boot ID, Unix time and Linux uptime in seconds.

```bash
# Record the finish on tgen after all required checks have passed.
printf '%s %s %s %s\n' "$(hostname)" "$(cat /proc/sys/kernel/random/boot_id)" \
  "$(date +%s.%N)" "$(cut -d' ' -f1 /proc/uptime)" > "$BP_EVIDENCE/reboot.finish"
# Measure uptime on one boot and reject clock drift over two seconds.
awk '
  NF != 4 || FNR != 1 || $3 !~ /^[0-9]+[.][0-9]+$/ || $4 !~ /^[0-9]+[.][0-9][0-9]?[0-9]?$/ {bad=1}
  {
    # Subtract whole seconds and fractions separately to keep the boundary exact.
    split($3,wall,"[.]")
    if (length(wall[2]) > 9) bad=1
    ns=substr(wall[2] "000000000",1,9)
    split($4,parts,"[.]")
    ms=parts[1]*1000+substr(parts[2] "000",1,3)
  }
  NR==1 {
    host=$1
    boot=$2
    start_s=wall[1]
    start_ns=ns
    start_ms=ms
  }
  NR==2 {
    elapsed_ms=ms-start_ms
    elapsed=elapsed_ms/1000
    wall_ns=(wall[1]-start_s)*1000000000+(ns-start_ns)
    drift_ns=wall_ns-elapsed_ms*1000000
    if ($1!=host || $2!=boot || elapsed_ms<=0) bad=1
    if (drift_ns < -2000000000 || drift_ns > 2000000000) bad=1
  }
  END {
    invalid = bad || NR!=2
    if (invalid)
      print "INVALID  Check timing markers, host, boot ID and clocks."
    else if (elapsed>900)
      printf "FAIL  Recovery upper bound %.12g s exceeds the 900 s limit.\n",elapsed
    else
      printf "PASS  Recovery upper bound %.12g s (limit 900 s).\n",elapsed
    exit (invalid || elapsed>900)
  }
' "$BP_EVIDENCE/reboot.start" "$BP_EVIDENCE/reboot.finish"
```

**Expected result** — `PASS` and exit code 0. Keep both original markers.
Uptime uses one to three decimal places. Unix time uses one to nine. The two durations may differ by at most two seconds.

| Verdict | Meaning |
| --- | --- |
| `PASS` | All checks finished within 900 seconds. |
| `FAIL` | The measured upper bound exceeded 900 seconds. |
| `INVALID` | Check the marker format, host, boot ID and clocks. The two elapsed times must agree within two seconds. |

A missing marker, a read error or no verdict also blocks acceptance.

---

<a id="verify"></a>

## Expected results

| Check | Required result |
| --- | --- |
| Reboot | The pre-reboot echo passed. One request changed the BF3 boot ID. |
| Provisioning | The client skipped completed onboarding. Client and post identities match. No corrective DPU writes were needed. |
| Service | Routing, SFs, OVS, hugepages, node resources, F5 readiness and traffic checks all passed again. |
| HTTP | A [fresh sample](validation.md#verify) passed after reboot. |
| Recovery time | All checks finished within 900 seconds on the same `tgen` clock. |

Record the verified upper bound. Missing state or a clock discontinuity prevents a `PASS`.

**Finish the deployment** — If every required check through step 9 passed, you can finish here. Otherwise preserve the failed attempt and return to the failed check.

---

[↑ Top](#9-verify-bf3-reboot-recovery) · [Overview](README.md) · [All steps](README.md#prepare-the-environment) · [References](README.md#references) · [← Previous](validation.md) · [Compare with the assisted deployment →](reference-run.md#results-and-deviations)
