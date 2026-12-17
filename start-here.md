# 1. Prepare the run

**Step 1 of 9** · [Overview](README.md) · [All steps](README.md#prepare-the-environment) · [References](README.md#references) · [Next →](baseline.md)

Verify the package and prepare the private settings file for this deployment. It keeps settings consistent across machines.

<a id="prerequisites"></a>

## Before you begin

- You need Git and Bash on your workstation. Step 1.1 needs no lab access.
- Check [host prerequisites](README.md#requirements) and confirm which host, VM and BF3 changes are authorized.

<a id="procedure"></a>

## In this step

**Start with 1.1.**

| Start here | Where you work | What you finish |
| --- | --- | --- |
| [1.1 · Package](#11-verify-the-package-and-create-the-private-directory) | Workstation | Verify files and create `private/`. |
| [1.2 · Owners](#12-confirm-inputs-with-their-owners) | Workstation | Agree on suppliers and deadlines. |
| [1.3 · Site settings](#13-prepare-the-environment-inputs) | Workstation and host | Create the settings file, check access and plan transfers. |
| [1.4 · Terminal checks](#14-check-every-new-terminal-or-phase) | Each target | Check the account and directory at each new terminal or phase. |

[Verify](#verify)

---

<a id="check-the-package-and-open-a-run-record"></a>
<a id="1-check-the-package-and-open-a-run-record"></a>
<a id="11-check-the-package-and-open-a-run-record"></a>
<a id="11-verify-the-package-and-prepare-the-private-files"></a>

### 1.1. Verify the package and create the private directory

**Run on** — Linux or macOS workstation · tester · Bash

Every command block in this guide needs Bash. Start it first if your terminal uses another shell, such as zsh on macOS.

```bash
bash
```

A failed check ends that Bash and returns you to the terminal's own shell. Type `bash` again before you continue.

Clone the guide. The cloned directory is the package root in every later step.

```bash
# Get the guide and enter its root directory.
git clone https://github.com/asode/bf3-sztp-f5-blueprint.git
cd bf3-sztp-f5-blueprint
```

Check that every file matches the manifest, then create `private/` for your site settings. Git ignores that directory.

Stop on a failed checksum or an existing `private/`. On macOS, `shasum -a 256 -c SHA256SUMS` verifies the files. The examples below assume Linux tools.

```bash
# Check every file against the package manifest.
set -euo pipefail
sha256sum -c SHA256SUMS
# Create an owner-only directory. An existing path stops the run.
umask 077
mkdir private
```

**Expected result** — Every file reports `OK` and `private/` is a new, empty directory accessible only to you.

---

<a id="confirm-inputs-with-their-owners"></a>

<a id="2-confirm-inputs-with-their-owners"></a>

### 1.2. Confirm inputs with their owners

**Run on** — Workstation · tester and suppliers

| Owner | What to arrange |
| --- | --- |
| Client maintainer | [Client files and instructions](#client-delivery) for one revision |
| Xverse operator | Service access, endpoint, trust information, registration, approved unconfigured pre/post templates and secure device exports |
| Lab and DHCP owners | Host, BF3, VM capacity, networks, NFS, cabling, test window and a reservation plan for the BF3 out-of-band (OOB) address |
| F5 license holder | Dependency and F5 Artifact Registry (FAR) access, license covering the test window |
| Tester | External Linux HTTP client (`tgen`) and [transfer and reboot paths](#working-directories-transfers-and-failure-handling) |

**Tools for later steps**

- **Transfers** — Verified SSH access, SCP or an approved file transfer tool, and `tar` with gzip support on both ends.
- **`tgen`** — Bash, curl, jq, awk, GNU coreutils, cmp, grep, `ip`, `arping` from iputils and sudo access for address probes. Add an SSH client if `tgen` sends the reboot request.

Confirm the host and allocation now.

<a id="client-delivery"></a>

**Before installing the BF3 OS**, check the [client requirements and tested revision](bom.md#bluefield-3-and-sztp). Obtain these from the maintainer.

- Linux ARM64 binary and matching systemd unit, SHA-256 checksums for both, revision, licenses and example configuration.
- Service user, restart policy and paths for binaries, settings, working files and persistent state.
- Discovery without provisioning, read-only status, retry and reset commands with expected output, exit codes and effects. Confirm what reset clears and how status distinguishes pending reports from acknowledged completion.

Use an authenticated channel for checksums, credentials and private exports. Keep credentials and exports out of the repository, archive and public logs.

<a id="who-runs-each-phase"></a>

<details>
<summary>Who runs each phase</summary>

| Role | Responsibility |
| --- | --- |
| Host operator | Check drivers, configure VM networks and NFS, verify the BF3 console and install the OS via RShim |
| cp1 operator | Build the control plane, verify handoff, install dependencies, deploy and check F5 |
| worker1 operator | Configure the runtime, join and verify the worker |
| BF3 operator | Set up the client and trust, monitor discovery, provisioning and boot state |
| HTTP tester (`tgen`) | Test traffic and time recovery |
| DHCP administrator | Reserve the address, verify option encoding and apply approved settings |
| Xverse operator | Register the device, select the service, save settings and activate onboarding |

</details>

<a id="required-kubernetes-node-names"></a>

#### 1.2.1 Required Kubernetes node names

Use these exact values in every copy of `private/run.env`. Each node's
`metadata.name` and `kubernetes.io/hostname` label must match the value
in its row. The supplied manifests use those labels to place workloads.

| Role | Variable | Required value | Where to set it |
| --- | --- | --- | --- |
| Control plane (cp1) | `BP_CP1_NODE` | `k8s-cp1` | Guest hostname and `nodeRegistration.name` in `artifacts/baseline/kubeadm-init.yaml` |
| Worker VM (worker1) | `BP_WORKER_NODE` | `k8s-worker1` | Guest hostname before joining the cluster |
| BlueField-3 | `BP_NODE` | `bf3` | `K8S_NODE_NAME` in [Xverse Pre-configuration](onboarding.md#53-save-and-verify-the-device-settings--xverse-02) |

Keep the Kubernetes names, selectors and affinity rules fixed. On the host, use
`BP_CP1_DOMAIN` and `BP_WORKER_DOMAIN` for libvirt. For [new VMs](baseline.md#24-create-or-reuse-the-two-vms), pass a separate hostname to cloud-init. Neither an SSH alias nor the BF3 Linux
hostname determines a Kubernetes node name.

<a id="inventory-and-ownership"></a>
<a id="1-agree-the-environment-with-its-owners"></a>

<a id="step-1--agree-the-environment-with-its-owners"></a>

<a id="confirm-allocations"></a>

#### 1.2.2 Confirm allocations

| What must be agreed | Who confirms it |
|---|---|
| Host and BF3 allocation, operator, test window and permitted changes | Lab owner |
| Host SSH address, sudo user and trusted host key | Lab owner |
| Management, VM, pod, service and external test networks, reserved addresses and NFS paths | Network/lab owner |
| BF3 DHCP reservation plan and the administrator responsible for option 143 | Network owner allocates the address. DHCP owner confirms the reservation before BF3 route and NFS tests. |
| Client/Xverse delivery and F5 dependency/license access | Named suppliers in the [delivery checklist](#12-confirm-inputs-with-their-owners). Missing delivery stays PENDING until its stated gate |

Prepare SSH and a recovery path for each guest, such as a serial console or a VNC viewer over SSH. A local or out-of-band host console is recommended for SSH recovery.

- Have the network owner check the [file map](baseline.md#reference-b--files-that-must-change-together), addresses, subnets and NFS paths for conflicts.
- Record who will supply each missing value and when. Treat allocations as planned until checked.

<a id="network-and-availability-boundaries"></a>
<a id="plan-the-return-paths"></a>

**Plan the return paths**

Reserve a stable BF3 management address across reboots and renewals. VM routes, firewall rules, NFS permissions and kubelet identity depend on it. The host routes traffic and provides NFS outside the cluster.

Draw these paths with the actual addresses. The example uses a routed node
network, a separate management NAT for the guests and an OOB network shared
by BF3 and the host. DHCP on the guest management network does not supply
the BF3 bootstrap response.

| Source | Destination | Next hop and expected source |
| --- | --- | --- |
| BF3 OOB | API `10.203.0.10:6443` and NFS `10.203.0.1:2049` | Host OOB address `BP_API_GATEWAY`, source `BP_BF3_IP` |
| Each VM | `BP_BF3_IP/32` | Host node bridge `10.203.0.1`, source its own NIC2 address |
| Each VM | Package repositories | NIC1 management default route |
| BF3 before ROUTE | DHCP, DNS, NTP, Xverse and package repositories | Existing management connectivity, independent of the temporary cluster route |

Check for overlaps with the host's routes, guest NAT, RShim link, pod and
Service ranges. Preserve the BF3 source address through the host for NFS.
Check the OS identity after BFB installation and the sZTP client identity before activation. In step 2.2.1, replace
the example BF3 address in [every dependent file](baseline.md#reference-b--files-that-must-change-together).

<a id="dhcp-preparation-and-disc-01"></a>
<a id="reference-c--dhcp-preparation-and-disc-01"></a>
<a id="reference-c--dhcpv4-option-143"></a>

#### 1.2.3 Arrange DHCPv4 option 143

Agree on a stable BF3 address with the network owner before host network setup. Use it consistently in the [dependent files](baseline.md#important-example-changing-the-bf3-address). You can install the BFB while the DHCP owner completes the reservation and option settings.

The reservation is compared with the installed card in [4.2.1](baseline-bf3.md#421-confirm-the-oob-address) and discovery is tested in [5.4.1](onboarding.md#541-test-the-installed-client-configuration).

<a id="confirm-the-selected-clients-option-143-contract-first"></a>

**Confirm the selected client's option 143 contract first**

For this blueprint the DHCP administrator supplies the Xverse bootstrap
endpoint in the BF3 OOB reservation's **DHCPv4 option 143**. Omit `server`
from the BF3 client YAML and omit `--server` from its command line.
The operator records the expected hostname and port separately for
verification. Keep certificate and device authentication checks enabled.

The [tested client parser](https://github.com/fl-sztp/sztp-client/blob/0b3fe5e74b02a9067937d06b727fa4b6c03192ac/dhcpclient/server.go)
accepts a URI list or a text address. The reference deployment used a single text
`host:port` value. In that profile the selected HTTPS URL in the client
log can include a scheme even though the DHCP text does not.

This single text address differs from the length-encoded URI list in [RFC 8572 section 8](https://www.rfc-editor.org/rfc/rfc8572.html#section-8).

> [!IMPORTANT]
> **Confirm the client version and DHCP option 143 encoding with the supplier before configuring DHCP.**

For an existing ISC DHCP 4.x lab only, the [host-specific example](artifacts/baseline/dhcpd-option143-hostport.conf.example) shows the single-address encoding. Use it only after the selected client's supplier confirms that it uses the same interpretation. Do not include an HTTPS scheme, RESTCONF path or URI-list encoding in that profile. The numeric option code and data format identify the wire value, not its local symbolic name. See the [ISC option definitions](https://kb.isc.org/docs/isc-dhcp-44-manual-pages-dhcp-options).

<a id="review-and-validate-the-dhcp-configuration"></a>

**Review and validate the DHCP configuration**

**Run on** — DHCP server · DHCP administrator · only when changing the configuration

If the existing reservation and option are correct, leave the server unchanged.

1. Work on a copy of the **whole existing configuration**.
2. Keep one declaration for option code 143.
3. Fill in the BF3 MAC/IP and endpoint.
4. Integrate the host entry without replacing other allocations.
5. Confirm that the reservation matches the actual client identity.
6. Confirm that the reserved address does not overlap a dynamic pool or another host.
7. Use a product-specific reviewed configuration if the DHCP server is not ISC DHCP.

For an existing ISC DHCP deployment, validate the entire candidate on the **DHCP server**.

```bash
# Check the proposed IPv4 configuration without restarting DHCP.
sudo dhcpd -t -4 -cf '<REVIEWED_COMPLETE_CANDIDATE_CONFIG>'
```

**Expected result** — Return code `0`. The administrator must separately approve installing the reviewed file and applying it through the identified service. Do not restart a shared DHCP server as an incidental blueprint step.

If you changed the configuration during a formal run, record the installed file’s SHA-256, the service and the application result. A reservation or a successful parse alone cannot establish discovery at startup.

[ISC host declarations](https://kb.isc.org/docs/isc-dhcp-44-manual-pages-dhcpdconf)

**Expected result** — Each item has an owner and deadline. Mark it `PENDING` until verified.

---

<a id="prepare-the-environment-inputs"></a>

<a id="3-prepare-the-environment-inputs"></a>

### 1.3. Prepare the environment inputs

<a id="private-shell-inputs-for-repeated-validation"></a>
<a id="2-create-your-private-files"></a>
<a id="step-2--create-the-two-private-files"></a>

<a id="understand-the-difference-between-the-files"></a>
<a id="create-the-two-private-files"></a>
<a id="131-prepare-the-working-copy"></a>
<a id="131-create-the-two-private-files"></a>

#### 1.3.1 Create the settings file

**Run on** — Workstation · tester · Bash in the checked package root

The block creates `private/run.env`. Every later command block loads its values with `source ./private/run.env`. The block also sets `BP_RUN`, the ID of this attempt, from the current UTC time. Run the block only on the workstation. Every other machine gets a copy of this file, so all machines share the same `BP_RUN`.

| Identifier | Where to use it |
| --- | --- |
| `BP_RUN` | Created with the file. Use it on every machine through recovery. |
| Post script’s `run_id` | Read it on BF3 in [5.5.6](onboarding.md#556-verify-post-completion-and-cleanup--sztp-01). Use it to [select the handoff directory](onboarding.md#561-select-the-correct-handoff-file) on `cp1`. |

Record boot IDs separately.

Changing `run.env` alone leaves the manifests unchanged. See [the five files affected by the BF3 address](baseline.md#important-example-changing-the-bf3-address) before editing the examples.

> [!WARNING]
> If the file exists, resume that attempt in the existing file or start in a fresh directory. Do not overwrite it.

<a id="create-the-templates"></a>

Copy the whole block once on the workstation. It writes `BP_RUN` and then appends `run.env.template` from the package root. Edit `private/run.env` after the block finishes. Leave the template unchanged.

```bash
# Protect local inputs and stop before replacing an earlier run.
set -euo pipefail
umask 077
mkdir -p private
chmod 700 private
test ! -e private/run.env

# Name this attempt by its UTC start time and write the ID as the first setting.
printf "BP_RUN='run-%s'\n" "$(date -u +%Y%m%d-%H%M%S)" > private/run.env

# Add the settings template from the package root.
cat run.env.template >> private/run.env

# Restrict the file to the operator who prepared it.
chmod 600 private/run.env
```

**Expected result** — `private/run.env` exists with mode `0600`. Open it in an editor. Each `<FILL_IN_STEP_…>` value names the step that fills it.

<a id="fill-in-the-files"></a>
<a id="132-fill-in-the-files"></a>

#### 1.3.2 Fill in the file

1. Keep the generated `BP_RUN`, for example `run-20261217-113045`. The ID becomes a Kubernetes namespace label and a directory name. For a new attempt, create a new file in a fresh working copy.
2. Enter the ten values below now, in the workstation's file. Use the allocations confirmed in [1.2.2](#122-confirm-allocations).
3. Leave each `<FILL_IN_STEP_…>` value for the step it names. That step shows the command and the field to copy.
4. Fill values in the workstation's file. [Step 2.2.3](baseline.md#send-the-archive-to-one-target) sends the file to each machine with its package. Three values are set on the machine that uses them: `BP_CA_HASH` and `BP_HANDOFF` on `cp1`, and `BP_TEST_INTERFACE` on `tgen`. The copies therefore differ after 2.2.3.
5. Review the file before loading it because Bash executes its contents.

| Variable | Value to enter |
| --- | --- |
| `BP_CP1_DOMAIN`, `BP_WORKER_DOMAIN` | Libvirt names for the two VMs. Keep the examples unless the host already uses those names. Step 2.4.1 checks them. |
| `BP_OS_VARIANT` | Libvirt OS profile of the guest release. Keep `ubuntu24.04` for Ubuntu Server 24.04. Step 2.4.1 checks it. |
| `BP_API_IP` | Kubernetes API address on the node network. It is `cp1`'s node address. |
| `BP_API_GATEWAY` | Host address on the OOB network. BF3 reaches the node network through it. |
| `BP_BF3_IP` | Reserved BF3 OOB address from the network owner. |
| `BP_HANDOFF_SOURCE` | NFS source of the handoff export: the host's node bridge address, a colon and the export path. |
| `BP_VIP` | Reserved external address for the published service. |
| `BP_SELF_IP` | Reserved external address for the F5 Self IP. It must differ from `BP_VIP`. |
| `BP_EXTERNAL_PREFIX` | Prefix length of the external test subnet, without a slash. |

**Run on** — Workstation now, then each target after transfer · package root

Repeat this check in each new Bash session.
See [common Bash commands](#14-check-every-new-terminal-or-phase) for the purpose of `set -euo pipefail` and `source`.

```bash
# Load the profile and confirm the run ID before using it in file names.
set -euo pipefail
source ./private/run.env
printf 'Run ID: %s\n' "$BP_RUN"
```

**Expected result** — For example, `Run ID: run-20261217-113045`. Check that every machine prints the same ID as the workstation.
If the check fails, compare the first line of the file with the workstation copy and repeat this block.

**Before step 7.5** — Prepare the `tgen` connection.

**Adapt the files in step 2.2.1** — After host inventory, use the [file map](baseline.md#reference-b--files-that-must-change-together) for YAML, XML, firewall and NFS settings.

<a id="keep-the-files-private-and-traceable"></a>

**Keep the file private and traceable** — Keep passwords, tokens and keys out of the file. For a formal test, keep its SHA-256 with each phase’s [evidence](reference-run.md#evidence-for-formal-tests).

<a id="working-directories-transfers-and-failure-handling"></a>

<a id="check-access-paths"></a>

<a id="132-check-access-paths"></a>

#### 1.3.3 Check access paths

**Run on** — Workstation now · each sender as its destination becomes reachable

Before inventory, verify SSH access to the host. For a full run, confirm you can reconnect to `tgen` if the session drops.

Plan the remaining routes now. Before use, verify each hop’s route, account, alias and host key from its sender. Record endpoints and package directories. Stop on any unverified target or file.

The example SSH aliases are `bp-host`, `bp-cp1`, `bp-worker1`, `bp-bf3` and `bp-tgen`.

| Operation | Direct path | Alternative |
| --- | --- | --- |
| Steps 2–7 package | Workstation → host, VMs, BF3 and `tgen` | Approved SSH route to each target |
| Step 3 worker join | cp1 → worker1 with a verified sender key | Use an authorized relay for the [private join file](baseline-cluster.md#transfer-worker-join). Verify both copies privately. Never copy a private SSH key. |
| Step 8 sample inputs | cp1 → tgen | Relay only the phase files through an approved workstation. Compare SHA-256 values at each hop. |
| Step 9 reboot | tgen → BF3 | Verified management host → BF3. Send once. Time the entire test on the same tgen boot. |

**Expected result** — Host access is verified. Each transfer has a route and the reboot has one sender.

---

<a id="start-each-work-session-consistently"></a>
<a id="at-every-new-terminal-or-phase"></a>

<a id="4-check-every-new-terminal-or-phase"></a>

### 1.4. Check every new terminal or phase

**Run on** — Current target · approved account · working directory specified in that step

1. **Target** — Check `hostname`, `id -un` and `pwd`. Host inventory (step 2.1) needs no package. After transfer, the default root is `$HOME/blueprint`.
2. **Shell** — Use Bash and `umask 077`. If the prompt belongs to another shell, type `bash` first. Use `set -euo pipefail` for installation and validation.
3. **Profile** — After installing the profile, [check the run ID](#132-fill-in-the-file) before writing run files. Keep the same shell until instructed to switch. Restore variables and functions after reconnecting.
4. **Access** — Check sudo before privileged commands.

Run inventory queries individually and check each exit code. Otherwise copy each applicable block in full, including comments, unless instructed differently.

| Common command | Why it appears |
| --- | --- |
| `set -euo pipefail` | Stop the block on an unhandled error, an unset variable or a failed command in a pipeline. |
| `source ./private/run.env` | Load machine settings. The template checks the ID format. Compare `BP_RUN` with the workstation value yourself. |
| `umask 077` | Keep new files and directories private to your account by default. |
| `set -C` or `set -o noclobber` | Prevent `>` from overwriting an existing regular file. |

<a id="sudo-access"></a>

| Account | How to check sudo access |
| --- | --- |
| Passwordless sudo for all commands, including the step 2 cloud-init user | Run `sudo -n true`. Expect exit 0 without a prompt. The cloud image locks the user’s password. |
| Account that requires a password | Run `sudo -v` interactively in the same terminal. Repeat after reconnecting or when authorization expires. |

Check host and BF3 accounts separately. If a required `sudo -n` command fails, stop and confirm permissions with the operator. Preserve the site’s sudo policy.

> [!WARNING]
> **Protect credentials** — Never trace or log tokens, private keys or unrestricted client output. Redact exports. Use fresh private directories and `set -C` for run files.

Keep outputs for later comparisons. Follow the [evidence guidelines](reference-run.md#evidence-for-formal-tests) for formal tests.

**Expected result** — Target, user and directory match the task. After profile setup, `BP_RUN` matches the value on the workstation. Stop on any mismatch.

<a id="when-a-step-fails"></a>

> [!IMPORTANT]
> **When a step fails** — Preserve the attempt with commands, times and exit codes. Return to the failed check in its step and record the diagnosis and authorized correction. A timeout alone never authorizes a reset or another run. Stop if discovery, status or retry instructions are missing for this client version.

---

## Verify

<a id="check-readiness-for-host-inventory"></a>

- [ ] The package passed its checksum check.
- [ ] The site owner has confirmed the host and BF3 allocation.
- [ ] The operator, test window and permitted scope are agreed.
- [ ] You have verified host SSH access, the host key and sudo privileges.
- [ ] The network plan has an owner and the known allocations are recorded.
- [ ] `private/run.env` exists and contains the known details.
- [ ] The three node variables match the [required names](#required-kubernetes-node-names).
- [ ] `BP_RUN` is set to a valid attempt ID.
- [ ] Each remaining input has an owner and a deadline.

Verify the host key before connecting. Do not start a task until its required inputs are available.

**Next** — [Inventory the host](baseline.md#21-identify-and-inventory-the-host--base-01)

<a id="transfers-for-later-steps"></a>
<a id="prepare-and-transfer-a-reviewed-package"></a>
<a id="send-the-archive-to-one-target"></a>

The archive and transfer instructions are in [step 2.2](baseline.md#22-review-the-files-and-transfer-the-package).

---

[↑ Top](#1-prepare-the-run) · [Overview](README.md) · [All steps](README.md#prepare-the-environment) · [References](README.md#references) · [Next → 2. Configure the host and build the VMs](baseline.md)
