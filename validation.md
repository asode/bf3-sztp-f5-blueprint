# 8. Verify HTTP

**Step 8 of 9** · [Overview](README.md) · [All steps](README.md#prepare-the-environment) · [References](README.md#references) · [← Previous](f5-deployment.md) · [Next →](recovery-validation.md)

Send HTTP requests to the VIP from the external client (`tgen`). Check the response bodies to confirm which Pods answered and which source address they saw.

**Test order** — `cp1` records identities → `tgen` sends requests → `cp1` rechecks TMM. BF3 needs an evidence directory for step 9. It sends no requests in this test.

<a id="prerequisites"></a>

## Before you begin

- [Step 7](f5-deployment.md#verify) passed.
- Use Bash and GNU coreutils on `cp1`, BF3 and the Linux test client (`tgen`). Check curl, jq, awk, cmp and the external interface on `tgen`. Check `ip` on BF3.

<a id="procedure"></a>

## In this step

| Start here | Where you work | What you finish |
| --- | --- | --- |
| [8.1 · Evidence](#81-prepare-evidence-on-each-machine--http-01) | `cp1`, BF3 and `tgen` | Set up a private directory on each machine. |
| [8.2 · Identities](#82-export-and-transfer-the-backend-and-tmm-identities) | `cp1` → `tgen` | Match the phase, backend list and TMM identity on both machines. |
| [8.3 · Requests](#83-test-the-vip-from-tgen) | `tgen` | Check the eight initial requests and any extra backend probes. |
| [8.4 · Comparison](#84-recheck-the-tmm-identity) | `cp1` | Verify that the TMM UID and IPv4 address stayed the same. |

[Expected results](#verify) · [Retry only if TMM changed](#retry-http)

> [!NOTE]
> **From step 9** — Keep `after` and [resume at the directory check](#check-http-phase). Preserve the accepted sample and the original timing markers. Skip directory creation in 8.1.

---

<a id="http-01-procedure"></a>
<a id="prepare-evidence-on-each-machine"></a>

<a id="1-prepare-evidence-on-each-machine--http-01"></a>

<a id="81-prepare-evidence-on-each-machine--http-01"></a>

### 8.1. Prepare evidence on each machine

**Run on** — Each of `cp1`, BF3 and `tgen` · test operator · package root

Use sudo for cluster reads on `cp1`.

Fill [private/run.env](start-here.md#131-create-the-settings-file) first.

**Every session** — Use the original `BP_RUN` from step 1 on all three machines. Keep the post script’s `run_id` separate from `BP_RUN`.

```bash
# Protect previous samples from overwrites and keep new evidence private.
set -euo pipefail
set -C
umask 077
# Use the same run ID to locate evidence on each machine.
source ./private/run.env
BP_EVIDENCE="$PWD/private/runs/$BP_RUN"
```

**First use only** — Create the directory once on each machine. Stop if it already exists. If you reconnected, [skip to verification](#verify-existing-directory).

```bash
# Create a fresh run directory so old samples cannot influence this test.
mkdir -p private/runs
mkdir "$BP_EVIDENCE"
```

<a id="verify-existing-directory"></a>

**All sessions** — Verify the original run directory. Keep these shells open.

```bash
# Confirm the original evidence directory exists before resuming.
test -d "$BP_EVIDENCE"
```

**Expected result** — All three machines have private directories for the same attempt. Keep `BP_EVIDENCE` at this root for the whole run.

Do not reuse files from a failed attempt. For formal tests, keep [protected evidence](reference-run.md#evidence-for-formal-tests).

---

<a id="capture-the-current-backend-identities-on-cp1"></a>

<a id="2-export-and-transfer-the-backend-and-tmm-identities"></a>

### 8.2. Export and transfer the backend and TMM identities

#### 8.2.1 Select the HTTP phase

**Run on** — `cp1` and `tgen` · test operator · original package-root shells

| Sample | Select on both machines | After 8.4 and [Expected results](#verify) |
| --- | --- | --- |
| `before` | First HTTP test, block below | [Prepare recovery](recovery-validation.md#91-restore-the-run-environment) |
| `after` | [Step 9 after reboot](recovery-validation.md#http-after) | [Record finish time](recovery-validation.md#finish-recovery) |

**First HTTP test only** — For the `after` sample, keep the phase selected in step 9 and [skip this assignment](#check-http-phase).

```bash
# Label the initial HTTP sample for comparison after the reboot.
BP_PHASE=before
```

#### 8.2.2 Choose the directory on both machines

<a id="check-http-phase"></a>

**Run on** — `cp1` and `tgen` · test operator · original shells

Keep the selected phase. After reconnecting, [restore 8.1](#81-prepare-evidence-on-each-machine--http-01) and reselect it.

**Choose the same directory on both machines.** Set `BP_SAMPLE_SUBDIR` in the next block.

| Situation | Value |
| --- | --- |
| First sample | `.` (the run directory) |
| `after` | The directory accepted for `before` in [8.4](#accepted-sample) |
| [Retry after a TMM change](#retry-http) | The new retry directory, for example `retry-1` |

```bash
# Select the original sample or a numbered retry to keep attempts separate.
BP_SAMPLE_SUBDIR=.
[[ "$BP_SAMPLE_SUBDIR" = . || "$BP_SAMPLE_SUBDIR" =~ ^retry-[1-9][0-9]*$ ]] || false
BP_SAMPLE_DIR="$BP_EVIDENCE/$BP_SAMPLE_SUBDIR"
# Reject missing directories and links that could redirect the evidence.
test -d "$BP_SAMPLE_DIR"
test ! -L "$BP_SAMPLE_DIR"
```

**Resuming a previous sample?** Stop here if you only need the directory.

- [Return to 8.4](#84-recheck-the-tmm-identity) to compare the original TMM. Keep the existing export.
- [Return to the retry instructions](#retry-http) to prepare a new directory after a confirmed TMM change.

**Starting a new sample** — Run the next block on both machines. It checks for required files and refuses to overwrite a sample.

```bash
# Name both identity files by phase so the two machines use the same sample.
[[ "$BP_PHASE" = before || "$BP_PHASE" = after || "$BP_PHASE" = after-lease ]] || false
BP_ENDPOINT_FILE="endpoints.$BP_PHASE.json"
BP_TMM_FILE="tmm.$BP_PHASE.txt"
printf 'Run %s | Sample %s | Directory %s\n' "$BP_RUN" "$BP_PHASE" "$BP_SAMPLE_SUBDIR"
# Require the original identities before accepting a later sample.
if [[ "$BP_PHASE" != before ]]
then
  test -s "$BP_SAMPLE_DIR/endpoints.before.json"
  test -s "$BP_SAMPLE_DIR/tmm.before.txt"
fi
# Require the recovery sample as well before testing lease renewal.
if [[ "$BP_PHASE" = after-lease ]]
then
  test -s "$BP_SAMPLE_DIR/endpoints.after.json"
  test -s "$BP_SAMPLE_DIR/tmm.after.txt"
fi
# Stop before overwriting an export or a previous set of HTTP responses.
test ! -e "$BP_SAMPLE_DIR/$BP_ENDPOINT_FILE"
test ! -e "$BP_SAMPLE_DIR/$BP_TMM_FILE"
test ! -e "$BP_SAMPLE_DIR/http.$BP_PHASE"
```

**Before exporting** — Match the printed run ID, phase and directory on `cp1` and `tgen`. The block above checks file presence only.

For each earlier phase, compare the SHA-256 of `endpoints.<phase>.json` and `tmm.<phase>.txt` on both machines with the [accepted values](#accepted-sample). Stop if any file, digest or successful comparison is missing or differs.

#### 8.2.3 Export the backend and TMM identities

**Run on** — `cp1` · sudo · package root

Keep this shell open for the final TMM comparison.

[Check sudo access](start-here.md#sudo-access). Compare the printed run, sample and directory
on both machines. Stop if any value differs.

**Define the reader** — Copy the entire function. When called, it requires one live,
Ready TMM pod on BF3 and returns its unique ID (UID) and IPv4 address. With Automap,
that IP is the source address the application should see.

<a id="define-tmm-reader"></a>

```bash
# Read the single Ready TMM's UID and IP to detect replacement during testing.
read_tmm_identity() {
  timeout 30s sudo -n kubectl --kubeconfig=/etc/kubernetes/admin.conf get pods \
    -n f5-bnk-instance -l app=f5-tmm -o json | python3 -c '
import ipaddress, json, sys
p, = json.load(sys.stdin)["items"]
m, s = p["metadata"], p["status"]
ready = [c["status"] for c in s["conditions"] if c["type"] == "Ready"]
if m.get("deletionTimestamp") or p["spec"]["nodeName"] != "bf3" or ready != ["True"] or not m["uid"]:
    sys.exit("No unique live Ready TMM on bf3")
print(m["uid"], ipaddress.IPv4Address(s["podIP"]))'
}
```

**Export once per phase** — `cp1` · same shell. Save the TMM identity and EndpointSlices
that identify the Service’s backends. If you only needed the function for the
[final comparison](#84-recheck-the-tmm-identity), return there now.

```bash
# Save TMM and backend identities before sending any requests.
read_tmm_identity > "$BP_SAMPLE_DIR/$BP_TMM_FILE"
timeout 30s sudo -n kubectl --kubeconfig=/etc/kubernetes/admin.conf get endpointslices \
  -n "$BP_APP_NAMESPACE" -l "kubernetes.io/service-name=$BP_APP_SERVICE" -o json \
  > "$BP_SAMPLE_DIR/$BP_ENDPOINT_FILE"
# Record both hashes so tgen can check the transfer.
sha256sum "$BP_SAMPLE_DIR/$BP_ENDPOINT_FILE" "$BP_SAMPLE_DIR/$BP_TMM_FILE"
```

**Expected result** — The export identifies one Ready TMM on BF3. Keep the two SHA-256 lines and the original files for comparison on `tgen`.

#### 8.2.4 Send the two files by one route

Use the [transfer path verified in step 1](start-here.md#working-directories-transfers-and-failure-handling). Run **one** of the following options. For a relay, [skip the direct commands](#relay-http).

**Run on** — Direct path only · `cp1` · SSH user · export shell

Adapt the alias and destination root if needed.

```bash
# Check the run directory and file names before using them in remote commands.
[[ "$BP_SAMPLE_SUBDIR" = . || "$BP_SAMPLE_SUBDIR" =~ ^retry-[1-9][0-9]*$ ]] || false
test "$BP_SAMPLE_DIR" = "$BP_EVIDENCE/$BP_SAMPLE_SUBDIR"
test "$BP_ENDPOINT_FILE" = "endpoints.$BP_PHASE.json"
test "$BP_TMM_FILE" = "tmm.$BP_PHASE.txt"
# Transfer the pair to tgen without overwriting an earlier sample.
BP_REMOTE_DIR="blueprint/private/runs/$BP_RUN/$BP_SAMPLE_SUBDIR"
for sample_file in "$BP_ENDPOINT_FILE" "$BP_TMM_FILE"
do
  ssh -n -o StrictHostKeyChecking=yes bp-tgen "test -d $BP_REMOTE_DIR && test ! -L $BP_REMOTE_DIR && test ! -e $BP_REMOTE_DIR/$sample_file && test ! -L $BP_REMOTE_DIR/$sample_file"
  scp -o StrictHostKeyChecking=yes "$BP_SAMPLE_DIR/$sample_file" "bp-tgen:$BP_REMOTE_DIR/$sample_file"
done
```

<a id="relay-http"></a>

**Run on** — Relay only · workstation · operator with approved access to both endpoints

Use the approved transfer tool to copy only these two files from `BP_SAMPLE_DIR` on cp1 to a fresh protected relay directory, then to the matching directory on tgen. Verify names and digests at each hop. Never replace an existing sample.

#### 8.2.5 Compare the received files

**Run on** — `tgen` · test operator · original shell for this phase

Compare both digests with cp1's values. Stop on any mismatch.

```bash
# Compare both hashes with cp1 before trusting the expected backends and TMM.
sha256sum "$BP_SAMPLE_DIR/$BP_ENDPOINT_FILE" "$BP_SAMPLE_DIR/$BP_TMM_FILE"
# Require exactly two fields for the TMM comparison and source address check.
read -r tmm_uid tmm_ip extra < "$BP_SAMPLE_DIR/$BP_TMM_FILE"
test -n "$tmm_uid"
test -n "$tmm_ip"
test -z "$extra"
```

**Expected result** — The file hashes match the two values from `cp1`. The TMM file contains exactly a UID and IPv4 address.

---

<a id="run-the-sample-on-tgen"></a>

<a id="3-test-the-vip-from-tgen"></a>

### 8.3. Test the VIP from tgen

#### 8.3.1 Identify the three Ready backends

**Run on** — `tgen` · test operator · same shell with the verified export and matching phase

Stop on any transfer error or digest mismatch. Extract the three distinct Ready Pod names for this Service. A missing or ambiguous Pod reference stops the test.

```bash
# Keep this phase's HTTP responses in a new directory.
export LC_ALL=C
BP_HTTP="$BP_SAMPLE_DIR/http.$BP_PHASE"
mkdir "$BP_HTTP"
# Build the expected list from exactly three distinct Ready backend pods.
jq -er --arg ns "$BP_APP_NAMESPACE" --arg svc "$BP_APP_SERVICE" '
  [.items[] | select(.metadata.namespace == $ns and
    .metadata.labels["kubernetes.io/service-name"] == $svc)
   | .endpoints[] | select(.conditions.ready == true and .conditions.terminating != true) | .targetRef
   | if .kind == "Pod" and .namespace == $ns and (.name | type) == "string" and .name != ""
     then .name else error("Invalid Ready Pod reference") end]
  | unique | if length == 3 then .[] else error("Expected three Ready Pods") end
' "$BP_SAMPLE_DIR/$BP_ENDPOINT_FILE" > "$BP_HTTP/expected"
cat "$BP_HTTP/expected"
```

**Expected result** — The list contains exactly three distinct Ready Pod names. Keep the evidence directory for this phase.

#### 8.3.2 Run the eight requests and any required extra probes

**Run on** — `tgen` · test operator · same sample shell

Run the loop once. It makes **eight initial requests**. If they all pass but one or more backends have yet to answer, the loop makes up to 30 additional `/hostname` requests (38 requests total).

| Requests | Required response |
| --- | --- |
| 1–6 · `/hostname` | One Ready Pod name, optionally followed by a single newline. All three must appear by the end of the sample. |
| 7 · `/echo` | Exactly `bnk-vip-ok`, with no trailing newline or extra bytes. |
| 8 · `/clientip` | This sample’s TMM IPv4 address and a decimal port from 1 to 65535, separated by a colon. A different SNAT policy needs its own expected source. |
| Up to 30 more · `/hostname` | Only when all eight pass and a backend is missing. Stop on failure or once all three appear. |

Every request must return curl exit code 0, HTTP 200 and a valid body. The log records UTC start, group, sequence, path, curl exit code, HTTP status and verdict. Keep each body and stderr file.

```bash
# Track backend coverage across eight requests and up to 30 extras.
touch "$BP_HTTP/seen"
for n in {1..38}
do
  # Check backend names six times, then test the echo and source address.
  group=initial
  path=/hostname
  if (( n == 7 ))
  then
    path='/echo?msg=bnk-vip-ok'
  elif (( n == 8 ))
  then
    path=/clientip
  elif (( n > 8 ))
  then
    # Stop extra requests on any failure or once all three backends have answered.
    if grep -q ' FAIL$' "$BP_HTTP/requests.log" || [[ "$(sort -u "$BP_HTTP/seen" | wc -l)" -eq 3 ]]
    then
      break
    fi
    group=supplemental
  fi
  # Save the body and errors separately so a failed request can be inspected.
  file="$BP_HTTP/$group-$n"
  start=$(date -u +%FT%T.%NZ)
  rc=0
  status=$(curl --disable --silent --show-error --noproxy '*' --interface "$BP_TEST_INTERFACE" \
    --connect-timeout 3 --max-time 5 --output "$file.body" --write-out '%{http_code}' \
    "http://$BP_VIP$path" 2>"$file.err") || rc=$?
  # Accept a response only if curl, HTTP status and the path-specific check all pass.
  verdict=FAIL
  if [[ "$rc" = 0 && "$status" = 200 && -s "$file.body" ]]
  then
    # Count only responses that name one of the exported Ready pods.
    if [[ "$path" = /hostname ]]
    then
      # Compare raw bytes. A shell variable would discard trailing newlines.
      while IFS= read -r pod
      do
        if printf '%s' "$pod" | cmp -s - "$file.body" ||
           printf '%s\n' "$pod" | cmp -s - "$file.body"
        then
          printf '%s\n' "$pod" >> "$BP_HTTP/seen"
          verdict=PASS
          break
        fi
      done < "$BP_HTTP/expected"
    # Require an exact echo, including the absence of a trailing newline.
    elif [[ "$path" = /echo* ]] && printf '%s' bnk-vip-ok | cmp -s - "$file.body"
    then
      verdict=PASS
    # Verify that the backend saw the TMM address and a valid source port.
    elif [[ "$path" = /clientip ]] && jq -eRs --arg ip "$tmm_ip" '
      split(":") as $parts
      | ($parts | length) == 2 and $parts[0] == $ip and
        ($parts[1] | test("^[1-9][0-9]{0,4}\\z") and (tonumber <= 65535))
    ' "$file.body" >/dev/null
    then
      verdict=PASS
    fi
  fi
  # Record each request separately so extra successes cannot hide failures.
  printf '%s %s %s %s %s %s %s\n' "$start" "$group" "$n" "$path" "$rc" "$status" "$verdict" \
    | tee -a "$BP_HTTP/requests.log"
done
```

#### 8.3.3 Check the complete sample

**Run on** — `tgen` · test operator · same sample shell

A `PASS` line covers one request.
Run the next block in the same shell to count failures and compare the distinct
backend names with the three Ready pods exported by `cp1`.

```bash
# Compare distinct responding backends and list any that never answered.
sort -u "$BP_HTTP/seen" > "$BP_HTTP/observed"
backends=$(wc -l < "$BP_HTTP/observed")
printf 'Backends reached %d/3\n' "$backends"
if (( backends < 3 ))
then
  printf 'Missing backend names\n'
  comm -23 "$BP_HTTP/expected" "$BP_HTTP/observed"
fi
# Require eight initial results, at most 30 extras and no failed requests.
awk '
  $2=="initial" {initial++}
  $2=="supplemental" {extra++}
  $2=="initial" && $NF=="PASS" {passed++}
  $NF!="PASS" {failed++}
  END {
    printf "Initial passed %d/8 | Additional %d | Failed %d\n",passed,extra,failed
    bad = initial!=8 || extra>30 || NR!=initial+extra || failed
    if (bad) print "FAIL  Check requests.log and the saved responses."
    exit (bad)
  }
' "$BP_HTTP/requests.log"
# Require an exact match to the original set of three Ready pods.
if ! cmp -s "$BP_HTTP/expected" "$BP_HTTP/observed"
then
  printf 'FAIL  Backend set does not match the three Ready Pods.\n' >&2
  false
fi
printf 'Requests and backends match. Recheck TMM on cp1.\n'
```

**Expected result** — `8/8` initial requests passed, zero requests failed and `3/3` backends responded by the end of the sample. Record initial and extra counts separately. Stop on failure and keep the evidence. Otherwise continue to 8.4.

---

<a id="4-recheck-the-tmm-identity"></a>

### 8.4. Recheck the TMM identity

**Run on** — `cp1` · sudo · original export shell

Continue only after 8.3 passes for the same run, phase and directory.

Read TMM again to confirm that the pod and its IP stayed the same **during this sample**.
TMM can legitimately change between the pre- and post-reboot samples.

**Reconnected?** [Restore 8.1](#81-prepare-evidence-on-each-machine--http-01), reselect the phase and [original directory](#check-http-phase), set `BP_TMM_FILE` to the original `tmm.<phase>.txt` filename and [restore only the reader](#define-tmm-reader). Do not export again.

```bash
# Reject the sample if TMM changed or its current identity cannot be read.
if read_tmm_identity | cmp - "$BP_SAMPLE_DIR/$BP_TMM_FILE"
then
  printf 'PASS  TMM UID and IP unchanged for %s (%s).\n' "$BP_PHASE" "$BP_SAMPLE_SUBDIR"
else
  printf 'FAIL  Could not verify the original TMM UID and IP.\n' >&2
  false
fi
```

**Expected result** — `PASS` for the TMM comparison and exit code 0. A read error stops the test. Use the retry below only for a confirmed identity change.

<a id="accepted-sample"></a>

**Accept the sample** only after this comparison and [Expected results](#verify) pass. For `after`, [record the finish time](recovery-validation.md#finish-recovery) immediately after verification.

Keep the following outputs private for each phase.

- The run ID, phase and directory printed in 8.2, both SHA-256 lines and the matching `PASS` line from 8.4.
- The original EndpointSlice and TMM files on `cp1` and `tgen`, including the TMM UID and IPv4 address, and the HTTP results on `tgen`.

After reconnecting, use the directory shown in the accepted output. For example, if `before` passed in `retry-1`, select `retry-1` for `after` on both machines. Stop if the accepted directory is unclear. Never infer success from a directory name.

<a id="retry-http"></a>

<details>
<summary>Changed TMM identity only · Preserve the failed sample and retry</summary>

If the TMM UID or IP changed during the sample, keep the failed evidence. Recheck the live backends. During recovery, keep the original deadline and timing markers.

**Run on** — cp1 and tgen · package root

1. If the shell exited, restore [8.1](#81-prepare-evidence-on-each-machine--http-01), the failed phase and [its original directory](#check-http-phase). Stop before the export checks.
2. Choose a directory name that is unused on both machines. Replace `retry-1` with that name on both.
3. Run the block to copy only the required identities from the previous directory.

```bash
# Preserve the failed sample by creating a separate numbered retry directory.
BP_RETRY=retry-1
[[ "$BP_RETRY" =~ ^retry-[1-9][0-9]*$ ]] || false
[[ "$BP_PHASE" = before || "$BP_PHASE" = after || "$BP_PHASE" = after-lease ]] || false
test -d "$BP_SAMPLE_DIR"
mkdir -m 700 "$BP_EVIDENCE/$BP_RETRY"
# Carry forward only earlier phases so this phase gets a fresh export.
for prior in before after
do
  if [[ "$prior" = "$BP_PHASE" ]]
  then
    break
  fi
  for prior_file in "endpoints.$prior.json" "tmm.$prior.txt"
  do
    cp "$BP_SAMPLE_DIR/$prior_file" "$BP_EVIDENCE/$BP_RETRY/"
    sha256sum "$BP_EVIDENCE/$BP_RETRY/$prior_file"
  done
done
```

Compare every copied digest with the [accepted SHA-256 values](#accepted-sample) for that phase. Stop on differences. For the failed phase, [select the new directory in 8.2](#check-http-phase), export a fresh pair and repeat through 8.4. Keep `BP_EVIDENCE` unchanged.

</details>

---

<a id="verify"></a>

## Expected results

| Check | Required result |
| --- | --- |
| Requests | The first 8 and any extra requests returned HTTP 200 with the expected content. Record extra requests separately. |
| Backends | All three current `Ready` Pods responded. |
| Source translation | The Automap IP and port passed the checks in [8.3](#83-test-the-vip-from-tgen). |
| Sample identity | Both export hashes matched. The TMM UID and IPv4 address stayed unchanged. |

**Next, follow the row for the sample you just verified.**

| Accepted sample | Continue here |
| --- | --- |
| `before` | [Prepare recovery in 9.1](recovery-validation.md#91-restore-the-run-environment). |
| `after` | [Record the finish time immediately](recovery-validation.md#finish-recovery) on the original `tgen` boot. |

<a id="acceptance-gates"></a>
<a id="client-compatibility-and-independent-reproduction"></a>

<a id="boot-01-and-lease-01-procedure"></a>
<a id="save-the-before-state"></a>
<a id="capture-live-sfovs-and-hugepages-on-bf3"></a>
<a id="capture-live-traffic-resource-conditions-on-cp1"></a>
<a id="verify-the-after-state-and-recovery-bound"></a>

> [!IMPORTANT]
> **Complete step 9 before recording overall success.**

---

[↑ Top](#8-verify-http) · [Overview](README.md) · [All steps](README.md#prepare-the-environment) · [References](README.md#references) · [← Previous](f5-deployment.md) · [Next → 9. Verify BF3 reboot recovery](recovery-validation.md)
