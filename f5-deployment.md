# 7. Deploy the F5 service

**Step 7 of 9** · [Overview](README.md) · [All steps](README.md#prepare-the-environment) · [References](README.md#references) · [← Previous](cluster-deployment.md) · [Next →](validation.md)

Deploy and license BIG-IP Next. The Traffic Management Microkernel (TMM) on BF3 will route requests from the virtual IP address (VIP) to three application Pods.

<a id="prerequisites"></a>

## Before you begin

- [Step 6](cluster-deployment.md#verify) passed, including the BF3 resource checks. Confirm license access, certificate validity and the remaining test window.
- Arrange the external test client (`tgen`) and reserve both addresses with the network owner before step 7.5.

<a id="procedure"></a>

## In this step

| Start here | Where you work | What you finish |
| --- | --- | --- |
| [7.1 · Shell](#71-prepare-the-f5-shell) | `cp1` | Load the profile and confirm the working directory. |
| [7.2 · Operator](#72-install-the-f5-operator-and-create-the-instance--cluster-04) | `cp1` | Check the chart, create the instance and inspect license usage. |
| [7.3 · License](#73-activate-the-connected-license--cluster-05) | `cp1` → NFS host | Verify activation, readiness, certificates and storage access. |
| [7.4 · Application](#74-deploy-the-application-and-gatewayclass--cluster-06) | `cp1` | Check the GatewayClass and three Ready backends. |
| [7.5 · Addresses](#75-check-addresses-and-publish-the-service--cluster-07) | `cp1` → `tgen` → `cp1` → `tgen` | Check both reservations, publish the service and verify the MAC. |

[Verify](#verify) · [From step 9, start at the read-only checks](#service-snapshot)

> [!NOTE]
> Recovery uses the step 9 shell. Read the service state and certificates, then [return to the snapshot](recovery-validation.md#final-cluster-snapshot). Skip deployment, activation and the installation waits.

---

<a id="prepare-the-f5-shell"></a>

<a id="1-prepare-the-f5-shell"></a>

### 7.1. Prepare the F5 shell

**Run on** — `cp1` · sudo · package root

If you are still in `artifacts/f5` after step 6, return to the package root before running this block. Keep the `cp1` shell open while you use `tgen`.

Verify `pwd` (normally `$HOME/blueprint`) and [check sudo access](start-here.md#sudo-access).
Replace `<SECONDS_THROUGH_PLANNED_END>` with the remaining test window including contingency time.
Define `k` (kubectl) and `h` (Helm) once per cp1 session.

```bash
# Load the run profile and work from the directory containing the F5 inputs.
set -euo pipefail
umask 077
source ./private/run.env
cd artifacts/f5
# Set the remaining test window for the certificate validity checks.
BP_WINDOW_SECONDS='<SECONDS_THROUGH_PLANNED_END>'
test "$BP_WINDOW_SECONDS" -gt 0
export BP_WINDOW_SECONDS
# Locate the same certificates for later validity checks.
BP_CWC_DIR="$PWD/private/cwc"
# Point kubectl and Helm at the same cluster without interactive sudo prompts.
k() {
  sudo -n kubectl --kubeconfig=/etc/kubernetes/admin.conf "$@"
}
h() {
  sudo -n helm --kubeconfig=/etc/kubernetes/admin.conf "$@"
}
```

**Expected result** — You are in `artifacts/f5` with a positive time window and the `k` and `h` functions available.

> [!NOTE]
> **After reconnecting during step 7** — Repeat only [7.1](#71-prepare-the-f5-shell) with the remaining time. Check what already exists and return to the last confirmed step and directory. Keep partial CWC output for review. Never repeat an installation to restore the shell. [Step 9](recovery-validation.md#91-restore-the-run-environment) defines its own time-limited functions.

---

<a id="cluster-04-patched-flo-cwc-and-cne"></a>
<a id="cluster-04-install-the-f5-operator-and-create-the-instance"></a>

<a id="2-install-the-f5-operator-and-create-the-instance--cluster-04"></a>

<a id="72-install-the-f5-operator-and-create-the-instance--cluster-04"></a>

### 7.2. Install the F5 operator and create the instance

The F5 Lifecycle Operator (FLO) manages the instance described by `CNEInstance`. Its CWC component handles license activation. Work in `artifacts/f5` and stop at any failed check.

<a id="patch-and-inspect-the-chart"></a>

#### 7.2.1 Patch and inspect the chart

**Run on** — `cp1` · sudo · original `artifacts/f5` shell

> [!WARNING]
> **Keep the original templates private.** The FLO archive contains OpenTelemetry (OTEL) key material.

Apply the affinity patch and replace the OTEL template **before the first render**.
Keep `USE_GATEWAY_SETTINGS=true` in the CNE manifest for the network resources used in this guide.

```bash
# Prepare a local chart copy so the downloaded archive stays unchanged.
mkdir -p flo
# The original chart contains a private OTEL key. Never print original templates.
tar -xzf artifacts/f5-lifecycle-operator-v2.30.0-0.5.2.tgz --no-same-owner --no-same-permissions -C flo
# Test the placement patch before applying it to the chart.
(cd flo/f5-lifecycle-operator && patch --dry-run -p1 < ../../observed/flo/affinity-nindent.patch && patch -p1 < ../../observed/flo/affinity-nindent.patch)
# Replace the bundled telemetry template and verify both modified files.
cp observed/flo/otel-secrets.yaml flo/f5-lifecycle-operator/templates/otel-secrets.yaml
printf '%s\n' '3f2cd12f796e9417d941e107ac1260961545814c5704f924de47e6e2ed318f8a  flo/f5-lifecycle-operator/templates/deployment.yaml' '2bdfc2778b8020689957b564c1d1d9ebca451cb42e95b57be19807732781f209  flo/f5-lifecycle-operator/templates/otel-secrets.yaml' | sha256sum -c -

# Render only the patched chart and check the private output before installation.
h template --dry-run=server f5-lifecycle-operator flo/f5-lifecycle-operator -n f5-cne-core -f observed/flo/values.yaml > private/flo-rendered.yaml
# Check for private key markers, Secret objects and the expected worker name.
python3 - <<'PYCHK'
import pathlib,re
s=pathlib.Path('private/flo-rendered.yaml').read_text()
assert 'PRIVATE KEY' not in s
assert not re.search(r'^kind: Secret\s*$',s,re.M)
assert 'k8s-worker1' in s
print('Patched render: no Secret objects/private keys, worker affinity present')
PYCHK
```

**Expected result** — The patch and both hash checks succeeded, the rendered chart has the
expected worker affinity and contains no Secret objects or private key
material. Continue in the same Bash session, still in `artifacts/f5`.

<a id="install-flo-and-prepare-cwc-certificates"></a>

#### 7.2.2 Install FLO and prepare CWC certificates

**Run on** — `cp1` · sudo · start in `artifacts/f5`

The block enters `private/cwc` for certificate generation and verification. Stay there until the [instance creation block](#724-create-the-cwc-credentials-and-cne-instance) returns you to `artifacts/f5`.

```bash
# Install the patched operator and check where its pods run.
h install f5-lifecycle-operator flo/f5-lifecycle-operator -n f5-cne-core -f observed/flo/values.yaml --wait --timeout=180s
k get deployments,pods -n f5-cne-core -o wide

# Generate the CWC certificate files in a new private directory.
mkdir private/cwc
cd private/cwc
tar -xzf ../../artifacts/f5-cert-gen-0.9.3.tgz --no-same-owner --no-same-permissions
mkdir api-server-secrets
# Save proof of both checks for this run, even if you reconnect later.
if DAYS_OF_VALIDITY=30 bash cert-gen/gen_cert.sh -s=api-server -a=f5-spk-cwc.f5-cne-core.svc.cluster.local -n=1 > generator.log 2>&1 &&
   make -C cert-gen/basic verify CLIENT_CERTS=1 > verify.log 2>&1
then
  (
    set -C
    printf '%s\n' "$BP_RUN" > cwc-verified.run
  )
  printf 'CWC generation and verification passed.\n'
else
  printf 'STOP: Check the private generator and verification logs.\n' >&2
  false
fi
```

#### 7.2.3 Validate the CWC certificate files

**Run on** — `cp1` · `artifacts/f5/private/cwc`

After reconnecting, repeat [7.1](#71-prepare-the-f5-shell), then `cd private/cwc`.
The first check requires both operations in 7.2.2 to have passed for this run.
If the record is missing or differs, stop. Review `generator.log` and
`verify.log` privately. Never create the record by hand or reuse partial output.

```bash
# Check all three certificate roles only after generation succeeds.
printf '%s\n' "$BP_RUN" | cmp - cwc-verified.run
for role in ca server client
do
 c="api-server-secrets/ssl/$role/certs/${role}_certificate.pem"
 f="api-server-secrets/ssl/$role/secrets/${role}_key.pem"
 # Reject early expiry and match each certificate to its key using public data.
 openssl x509 -in "$c" -checkend "${BP_WINDOW_SECONDS:?Repeat step 7.1}" -noout -dates -fingerprint -sha256
 cert_pub=$(openssl x509 -in "$c" -pubkey -noout)
 key_pub=$(openssl pkey -in "$f" -pubout)
 test -n "$cert_pub"
 test "$cert_pub" = "$key_pub"
done
# Verify the trust chain, service hostname and client certificate purpose.
openssl verify -CAfile api-server-secrets/ssl/ca/certs/ca_certificate.pem -purpose sslserver -verify_hostname f5-spk-cwc.f5-cne-core.svc.cluster.local api-server-secrets/ssl/server/certs/server_certificate.pem
openssl verify -CAfile api-server-secrets/ssl/ca/certs/ca_certificate.pem -purpose sslclient api-server-secrets/ssl/client/certs/client_certificate.pem
```

**Expected result** — The run matches, all three key pairs match, validity covers the test window and both chains pass. Keep the three SHA-256 fingerprints for [7.3.5](#735-check-certificate-validity).

<a id="create-the-cwc-credentials-and-cne-instance"></a>

#### 7.2.4 Create the CWC credentials and CNE instance

> [!WARNING]
> **Keep certificate inputs private.** Admission errors can repeat certificate data. Both commands save errors in the private CWC directory. On failure, stop and inspect the matching file privately. Redact sensitive values before recording any diagnostics.

**Run on** — `cp1` · sudo · `artifacts/f5/private/cwc` with the same `k` function

Create the CWC credentials first. The block then returns to `artifacts/f5`,
labels BF3 for TMM placement and creates the CNE instance.

```bash
# Validate the CWC certificate objects on the server before creating them.
k create --dry-run=server -n f5-cne-core -f cwc-license-certs.yaml -f cwc-license-client-certs.yaml -o name 2>cwc-dry.err
# Submit the same objects only after validation succeeds.
k create -n f5-cne-core -f cwc-license-certs.yaml -f cwc-license-client-certs.yaml -o name 2>cwc-create.err
# Inspect the server identity and return to the F5 working directory.
openssl x509 -in api-server-secrets/ssl/server/certs/server_certificate.pem -noout -subject -issuer -dates -ext subjectAltName
cd ../..
# Mark BF3 for TMM placement, then validate and create the F5 instance.
k label node bf3 app=f5-tmm
k create --dry-run=server -f proposed/cne-instance.yaml -o name
k create -f proposed/cne-instance.yaml -o name
k get cneinstance -n f5-bnk-instance
```

#### 7.2.5 Wait for CWC and inspect the license quota

**Run on** — `cp1` · sudo · original shell in `artifacts/f5`

**Both license paths** — Use the selected deployment’s name. Allow up to 300 seconds for CWC to appear and another 300 seconds for rollout. On timeout, inspect events, pods and PVCs without displaying Secret data.

> [!IMPORTANT]
> Leave the quota unchanged. Stop if the quota, its usage or the license owner is unclear.

```bash
# Wait for the licensing component to appear and finish rolling out.
k wait deployment/f5-spk-cwc -n f5-cne-core --for=create --timeout=300s
k rollout status deployment/f5-spk-cwc -n f5-cne-core --timeout=300s
# Inspect quota usage before deciding whether to create a license.
k get resourcequota f5-single-license-quota -n f5-cne-core -o yaml
```

Record the quota name, hard limit and used value from the YAML. Save the rollout output and exit code. Stop if the result is empty.

| License for this instance | Next action |
| --- | --- |
| Existing | Usage may be `1`. Review the license and quota with the owner. If approved, [go directly to 7.3.3](#733-wait-for-readiness-during-installation). |
| New | Wait up to 90 seconds for usage to reach `0`. Continue only when the slot is free. |

**New license only**

```bash
# For a new license only, wait for the unused slot to appear.
k wait resourcequota/f5-single-license-quota -n f5-cne-core --for='jsonpath={.status.used.count/licenses\.k8s\.f5net\.com}=0' --timeout=90s
```

**Expected result** — CWC is available and the quota has a free slot for the new license. Continue to 7.3.1.

---

<a id="cluster-05-connected-license"></a>

<a id="3-activate-the-connected-license--cluster-05"></a>

<a id="73-activate-the-connected-license--cluster-05"></a>

### 7.3. Activate the connected license

**Run on** — `cp1` · sudo · `artifacts/f5` with `k` after the CWC and quota checks

> [!IMPORTANT]
> **Existing license** — Review the license and quota with the owner. Stop on any uncertainty. For an approved existing license, skip creation and [check readiness](#733-wait-for-readiness-during-installation).

#### 7.3.1 Choose the issuer keys for a new license

<a id="teemjwks-activation-check"></a>

F5's [2.4.1 known issue 2569605-1](https://clouddocs.f5.com/bigip-next-for-kubernetes/latest/releases/release-notes-bnk-2.4.1.html#id33)
describes activation failure involving TEEM certificate expiry for GA 2.3.x
and 2.4.x. This is an applicability check for the selected 2.4.0/CWC runtime,
not proof that this lab has the problem. Do not upgrade the BOM automatically.

> [!IMPORTANT]
> **After a failed activation** — Inspect the existing License. Stop before replacing any state or retrying activation. The vendor workaround deletes license state and restarts CWC. Prepare that as a separate reviewed change.

**Run on** — `cp1` · sudo · admin context

Check the CWC image before choosing the issuer keys.

```bash
# Identify the CWC image to check which verification keys it uses.
sudo -n kubectl --kubeconfig=/etc/kubernetes/admin.conf get deployment f5-spk-cwc \
  -n f5-cne-core -o 'jsonpath={.spec.template.spec.containers[*].image}{"\n"}'
```

Before creating the License, check the UTC clock, CWC version and issuer environment
with the license holder. Choose one source for the issuer’s public keys.

| Key source | What to do |
| --- | --- |
| Bundled keys are valid | Skip the ConfigMap command. Use the connected License manifest below without the extra key reference. |
| Issuer requires refreshed keys | Follow the [activation check](#teemjwks-activation-check). Obtain the approved JSON Web Key Set (JWKS) from the owner as `private/cwc-jwks.json`. |

**Refreshed keys only** — Confirm the approved HTTPS source, key ID, certificate
validity through the test window and digest. Stop if uncertain. Never send the license
token to a key download URL. Create the ConfigMap only if absent. For an existing
ConfigMap, verify ownership, contents and key before reuse. Never replace it in place.

```bash
# Supply the approved keys when CWC needs updated verification keys.
k create configmap cwc-jwks-cm -n f5-cne-core --from-file=key=private/cwc-jwks.json
```

#### 7.3.2 Prepare and validate the private License

**Run on** — `cp1` · sudo · `artifacts/f5` · new license only

> [!WARNING]
> **New license with either key source** — Confirm authorization to send the JWT to F5 for connected activation. In `artifacts/f5`, prepare `private/license.yaml` locally with restrictive permissions. Replace the `jwt` placeholder privately so CWC can request activation. Never print the populated spec, commit it or share admission errors that could expose it.

```yaml
apiVersion: k8s.f5net.com/v1
kind: License
metadata:
  name: f5-cne-cluster-license
  namespace: f5-cne-core
spec:
  operationMode: connected
  jwt: "<PRIVATE_VALUE>"
```

**Refreshed keys only** — Point CWC to the approved verification keys. Add this reference under `spec` at the same indentation as `jwt`. Omit it for bundled keys.

```yaml
  jwksConfigMapRef:
    name: cwc-jwks-cm
    key: key
```

**New license with either key source** — Validate and create the private License once. Stop if the dry run fails.

```bash
# Validate the license before creation and keep admission errors private.
k create --dry-run=server -f private/license.yaml -o name 2>private/license-dry-run.err
k create -f private/license.yaml -o name 2>private/license-create.err
```

If creation fails, stop and check existing state before deciding on a retry.

<a id="verify-service-readiness-on-cp1"></a>

#### 7.3.3 Wait for readiness during installation

**Run on** — `cp1` · sudo · `artifacts/f5` with the same `k` function

**Installing F5** — Wait for the license, instance, TMM and both DSSM groups below.
Stop on timeout or mismatch.

**Returning from step 9** — Skip these installation waits. Keep the [recovery deadline](recovery-validation.md#capture-selected-state)
and go straight to the [read-only comparisons](#service-snapshot).

```bash
# Wait for activation before checking the F5 instance and its traffic engine.
k wait licenses.k8s.f5net.com/f5-cne-cluster-license -n f5-cne-core \
  --for='jsonpath={.status.state}=Active' --timeout=300s
k wait cneinstance/f5-bnk-instance -n f5-bnk-instance --for=condition=Available --timeout=480s
k wait pods -n f5-bnk-instance -l app=f5-tmm --for=condition=Ready --timeout=300s
# Require all three replicas of each DSSM group before testing the service.
for group in f5-dssm-db f5-dssm-sentinel
do
  k wait "statefulset/$group" -n f5-bnk-instance --for='jsonpath={.status.readyReplicas}=3' --timeout=300s
done
```

#### 7.3.4 Compare the live service state

<a id="service-snapshot"></a>

**Run on** — `cp1` · sudo · current shell with `k`

Run checks 1–4 in order,
then check certificates. Stop at the first error. During recovery use the
step 9 shell and keep the original 900-second deadline.

**1. License** — Read only the state field.

```bash
# Read only the license state and fail if it is missing or inactive.
if ! license_state=$(k get licenses.k8s.f5net.com f5-cne-cluster-license \
  -n f5-cne-core -o jsonpath='{.status.state}')
then
  printf 'FAIL  Could not read license state.\n' >&2
  false
elif [[ "$license_state" != Active ]]
then
  printf 'FAIL  License state is %s. Expected Active.\n' "${license_state:-missing}" >&2
  false
else
  printf 'PASS  License Active\n'
fi
```

**2. CNE instance** — Require `Available` for the current configuration.

```bash
# Reject an Available result left over from an older configuration.
k get cneinstance f5-bnk-instance -n f5-bnk-instance -o json | python3 -c '
import json, sys
d = json.load(sys.stdin)
a, = [c for c in d["status"]["conditions"] if c["type"] == "Available"]
if a["status"] != "True" or a["observedGeneration"] != d["metadata"]["generation"]:
    sys.exit("FAIL  CNE unavailable for the current generation")
print("PASS  CNE Available, generation", a["observedGeneration"])'
```

**3. TMM** — Check the BF3 pod, all four containers and both readiness gates.

```bash
# Check the TMM image, BF3 placement, four containers and both readiness gates.
k get pods -n f5-bnk-instance -l app=f5-tmm -o json | python3 -c '
import json, sys
p, = json.load(sys.stdin)["items"]
s = p["status"]
c = {x["type"]: x["status"] for x in s["conditions"]}
g = [x["conditionType"] for x in p["spec"]["readinessGates"]]
rows = s["containerStatuses"]
tmm, = [x for x in rows if x["name"] == "f5-tmm"]
if (p["metadata"].get("deletionTimestamp") or p["spec"]["nodeName"] != "bf3"
    or s["phase"] != "Running" or len(rows) != 4 or not all(x["ready"] for x in rows)
    or sorted(g) != ["ConfigurationDone", "RoutingDone"]
    or any(c.get(k) != "True" for k in g + ["Ready"])
    or tmm["image"] != "repo.f5.com/images/tmm-img:v10.204.15-0.1.46" or not tmm["imageID"]):
    sys.exit("FAIL  TMM placement, image or readiness mismatch")
print("TMM on bf3 | Containers 4/4 | Gates 2/2 |", p["metadata"]["name"])
print("Image ID", tmm["imageID"])'
```

Compare the image ID with the approved delivery and the [TMM digest for this profile](bom.md#f5-big-ip-next-for-kubernetes). Stop on a mismatch.

**4. DSSM** — Require three ready replicas in each group.

```bash
# Verify both DSSM groups still have three desired and three ready replicas.
k get statefulsets f5-dssm-db f5-dssm-sentinel -n f5-bnk-instance -o json | python3 -c '
import json, sys
rows = json.load(sys.stdin)["items"]
if {x["metadata"]["name"] for x in rows} != {"f5-dssm-db", "f5-dssm-sentinel"}:
    sys.exit("FAIL  Missing DSSM group")
for x in rows:
    name = x["metadata"]["name"]
    if x["spec"]["replicas"] != 3 or x["status"].get("readyReplicas") != 3:
        sys.exit("FAIL  Expected 3/3 ready replicas for " + name)
    print("PASS ", name, "3/3")'
```

**Expected result** — License `Active`, CNE `Available`, TMM `4/4` with `2/2` gates and the approved image, and both DSSM groups `3/3`. Finish with the certificate checks below.

#### 7.3.5 Check certificate validity

**Run on** — `cp1` · sudo · keep the current `k` function and shell

Check managed certificates and the three fixed CWC certificates. Use the directory set in 7.1 or, during recovery, 9.1.2.

```bash
# Check when F5 certificates expire and whether they are ready for use.
k get certificates -A -o custom-columns='NAMESPACE:.metadata.namespace,NAME:.metadata.name,READY:.status.conditions[?(@.type=="Ready")].status,REVISION:.status.revision,EXPIRES:.status.notAfter,RENEWS:.status.renewalTime'
# Confirm the original CWC identities and validity without reading private keys.
for role in ca server client
do
  openssl x509 -in "$BP_CWC_DIR/api-server-secrets/ssl/$role/certs/${role}_certificate.pem" \
    -noout -dates -fingerprint -sha256
done
```

Every required certificate must be Ready and currently valid. Check
`notAfter` for each. Fixed credentials, the internal CA and external OTEL
inputs must cover the agreed window. Match all three CWC fingerprints to
[7.2.3](#723-validate-the-cwc-certificate-files) and confirm their dates still cover the window. For automatically renewed certificates,
verify a healthy issuer and a scheduled `renewalTime` before expiry.
Investigate missing or overdue renewals. Confirm license expiry and capacity
with the license holder.

> [!NOTE]
> **Recovery only** — After checking validity, [return to the state capture](recovery-validation.md#final-cluster-snapshot).

If activation fails, use the [TEEM/JWKS diagnostic](#teemjwks-activation-check)
before considering any state-changing recovery.

**After F5 provisions its volumes** — On the NFS host, repeat the [export and directory checks](baseline.md#export-check). The CSI directory can now be `0777` as agreed in 6.2.2. The handoff directory must remain `0755`. Stop if ownership, clients or export options changed, or if the actual permissions exceed the approved scope.

---

<a id="cluster-06-application-and-gatewayclass"></a>

<a id="4-deploy-the-application-and-gatewayclass--cluster-06"></a>

<a id="74-deploy-the-application-and-gatewayclass--cluster-06"></a>

### 7.4. Deploy the application and GatewayClass

**Run on** — `cp1` · sudo · `artifacts/f5` in the [7.1 shell](#71-prepare-the-f5-shell)

Proceed only after the license, readiness and certificate checks pass.

```bash
# Validate and deploy the test application in its own namespace.
k create namespace opi-bnk-test
k apply --dry-run=server -f inputs/bnk-agnhost
k apply -f inputs/bnk-agnhost
# Check pod placement and the Service's live backend addresses.
k rollout status deployment/agnhost -n opi-bnk-test --timeout=120s
k get pods,services -n opi-bnk-test -o wide
k get endpointslices -n opi-bnk-test -l kubernetes.io/service-name=agnhost -o yaml
# Register the GatewayClass and wait for a controller to accept it.
k create --dry-run=server -f inputs/bnk-gateway/gatewayclass.yaml -o name
k create -f inputs/bnk-gateway/gatewayclass.yaml
k wait gatewayclass/opi-bnk --for=condition=Accepted --timeout=180s
```

Before allocating addresses, verify the controller, current generation
and three distinct live backends on **cp1** in the same shell.

```bash
# Verify that the expected F5 controller accepted this GatewayClass revision.
k get gatewayclass opi-bnk -o json | python3 -c '
import json, sys
d = json.load(sys.stdin)
a, = [c for c in d["status"]["conditions"] if c["type"] == "Accepted"]
if (d["spec"]["controllerName"] != "f5.com/f5-bnk-instance-f5-cne-controller"
    or a["status"] != "True" or a["observedGeneration"] != d["metadata"]["generation"]):
    sys.exit("GatewayClass controller or generation mismatch")'
# Count distinct Ready backend pods and exclude pods that are shutting down.
k get endpointslices -n "$BP_APP_NAMESPACE" -l "kubernetes.io/service-name=$BP_APP_SERVICE" -o json | python3 -c '
import json, sys
pods = set()
for item in json.load(sys.stdin)["items"]:
    for ep in item["endpoints"]:
        c = ep["conditions"]
        if c.get("ready") is True and not c.get("terminating"):
            ref = ep["targetRef"]
            if ref["kind"] != "Pod" or ref["namespace"] != item["metadata"]["namespace"] or not ref["name"]:
                sys.exit("Bad backend reference")
            pods.add(ref["name"])
if len(pods) != 3:
    sys.exit("Expected three Ready Pods")
print(sorted(pods))'
```

**Expected result** — The GatewayClass is accepted for the current generation by the expected controller. Three distinct backends are Ready.

<a id="address-approval"></a>

> [!IMPORTANT]
> Stop here if address allocation has not been approved.

---

<a id="cluster-07-address-reservation-and-traffic-resources"></a>

<a id="5-check-addresses-and-publish-the-service--cluster-07"></a>

<a id="75-check-addresses-and-publish-the-service--cluster-07"></a>

### 7.5. Check addresses and publish the service

#### 7.5.1 Match the reservation to the gateway settings

**Run on** — `cp1` · sudo · `artifacts/f5` after step 7.4

Keep this shell open.

Confirm the workload checks and the address owner’s reservation. Match both ends of each
single-address pool in `inputs/bnk-gateway/infra-external.draft.yaml`
to [the external profile](baseline.md#reference-b--files-that-must-change-together).
Check that Automap is selected in GatewaySettings.

| Probe from `tgen` | Expected for both the reserved VIP and Self IP |
| --- | --- |
| Before publishing | No reply. Stop on a conflict. |
| After the gateway and route checks pass | Replies from the external SF1 function MAC. |

#### 7.5.2 Prepare the external test client

**Run on** — Workstation · tester · working copy, only if `tgen` still needs the transfer

[Transfer the reviewed package](baseline.md#send-the-archive-to-one-target) and follow its verification steps on `tgen`.

#### 7.5.3 Check both addresses before publication

**Run on** — `tgen` · sudo for the address probes · package root

Keep this shell open.

```bash
# List the tgen interfaces and their IPv4 addresses.
ip -brief -4 address
```

Find the interface whose address is in the same subnet as `BP_VIP`. The example used `ens1f1np1` with `172.16.3.1/24`. Set `BP_TEST_INTERFACE` to that name in `private/run.env` on `tgen`.

Confirm the adapted manifest, the `private/run.env` for this attempt and both address allocations.
Compare the interface, IPv4 subnet
and prefix length to the approved link. Only on the allocated L2 network,
use iputils arping to probe both distinct reserved addresses.

```bash
# Check the test interface and require separate addresses for the VIP and TMM.
set -euo pipefail
source ./private/run.env
test "$BP_VIP" != "$BP_SELF_IP"
ip -brief -4 address show dev "$BP_TEST_INTERFACE"
printf 'Expected external prefix /%s\n' "$BP_EXTERNAL_PREFIX"
```

Stop on a mismatch. Otherwise continue on **tgen**.

```bash
# Probe both reserved addresses for conflicts before publishing the service.
sudo arping -D -I "$BP_TEST_INTERFACE" -c 3 -w 5 "$BP_VIP"
sudo arping -D -I "$BP_TEST_INTERFACE" -c 3 -w 5 "$BP_SELF_IP"
```

**Expected result** — Both conflict probes return RC=0 with no replies. This is an instantaneous conflict probe. If a conflict exists, stop and allocate a consistent replacement profile.

#### 7.5.4 Publish and verify the traffic resources

**Run on** — `cp1` · sudo · return to the original `artifacts/f5` shell with `k`

> [!IMPORTANT]
> Run the creation block once, only after both conflict probes pass and the owner confirms the reservations.

```bash
# Validate and create the external network configuration before the listener.
k create --dry-run=server -f inputs/bnk-gateway/infra-external.draft.yaml -o name
k create -f inputs/bnk-gateway/infra-external.draft.yaml
k create -f inputs/bnk-gateway/gatewaysettings.draft.yaml
# Publish the HTTP listener and route requests to the test application.
k create -f inputs/bnk-gateway/gateway-http.draft.yaml
k create -f inputs/bnk-gateway/httproute-agnhost.draft.yaml
```

Verify the resource namespaces in the manifests before running the queries.

On **cp1**, allow up to 180 seconds for reconciliation. Repeat only
these reads until all conditions below match or the deadline expires.

```bash
# Compare live network, listener and route status with the submitted settings.
k get gatewayclass opi-bnk -o yaml
k get infra.gateway.k8s.f5.com opi-bnk -n f5-bnk-instance -o yaml
k get gatewaysettings.gateway.k8s.f5.com opi-bnk-http -n opi-bnk-test -o yaml
k get gateway,httproute -n opi-bnk-test -o yaml
```

The `.draft` suffix comes from the source filenames. Check the live resources before accepting them.

<a id="traffic-conditions"></a>

**Expected result** — The outputs match every row below. Each named condition must
have `status=True` and `observedGeneration` equal to the current
`metadata.generation`. Missing or stale conditions do not pass.

| Resource / status location | Required conditions and fields |
| --- | --- |
| GatewayClass `status.conditions` | Accepted, controller `f5.com/f5-bnk-instance-f5-cne-controller` |
| Infra and GatewaySettings `status.conditions` | Accepted, ResolvedRefs, Programmed |
| Gateway `status.conditions` | Accepted, ResolvedRefs, Programmed and the selected `BP_VIP` in `status.addresses` |
| Gateway `http` listener | Accepted, ResolvedRefs, Programmed and `attachedRoutes=1` |
| HTTPRoute parent for `opi-bnk-http`, section `http`, expected namespace/controller | Exactly one matching parent, Accepted and ResolvedRefs |

For HTTPRoute, match the controller, parent name and listener section. If
`parentRef.namespace` is omitted, use the route's namespace (`opi-bnk-test`
in this profile). Reject a conflicting explicit value or an ambiguous parent.

Also verify the current Ready EndpointSlices. Keep the conditions and verdict for comparison [during recovery](recovery-validation.md#94-verify-live-traffic-resources-on-cp1).
Diagnose pending resources before making changes.

#### 7.5.5 Verify both addresses after publication

**Run on** — `tgen` · sudo · original terminal with the verified interface and addresses

Check ownership only after the conditions pass.

```bash
# Check that both published addresses now answer with the expected BF3 MAC.
sudo arping -I "$BP_TEST_INTERFACE" -c 3 -w 5 "$BP_VIP"
sudo arping -I "$BP_TEST_INTERFACE" -c 3 -w 5 "$BP_SELF_IP"
```

**Expected result** — Both addresses reply from the external SF1 function MAC confirmed by the handoff and live devlink. The Linux representor may have a different MAC. Stop on missing or unexpected replies. ARP cannot establish an address reservation.

---

## Verify

- [ ] The license is `Active` for this instance. [TMM and its dependencies](#service-snapshot) are ready on the intended nodes.
- [ ] The Gateway and HTTPRoute are accepted. All three application backends are `Ready`.
- [ ] The VIP and Self IP both resolve to the external SF1 function MAC.


---

[↑ Top](#7-deploy-the-f5-service) · [Overview](README.md) · [All steps](README.md#prepare-the-environment) · [References](README.md#references) · [← Previous](cluster-deployment.md) · [Next → 8. Verify HTTP](validation.md)
