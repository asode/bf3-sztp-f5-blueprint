<a id="assisted-bf3-deployment-1315-december-2026"></a>
<a id="release-readiness"></a>

# Test results and coverage

[Overview](README.md) · [All steps](README.md#prepare-the-environment) · [References](README.md#references) · [← Bill of materials](bom.md) · [Contributors →](contributors.md)

[Lab setup](#what-the-lab-established) · [Results and deviations](#results-and-deviations) · [Local checks](#what-local-checks-establish) · [Reproduction](#reproducing-the-results) · [Licensing](contributors.md#licensing)

## Current delivery

**Guide version `2026-12-17.18`** · [Start a deployment](start-here.md#11-verify-the-package-and-create-the-private-directory)

| Test scope | Result |
| --- | --- |
| [Assisted deployment, 17 December 2026](#results-and-deviations) · guide `2026-12-17.14` | PASS · steps 1–9 with the adaptations below |
| Full hardware run of `2026-12-17.18` | Unverified until a [run record](#evidence-for-formal-tests) matches this package checksum |
| [Independent reproduction](#reproducing-the-results) | Requires a separate run by a second tester |

---

<a id="opi-deliverables"></a>

## What the lab established

The test covered the [HTTP service use case](README.md#use-case) on one host.

On 17 December, the operator built two new Ubuntu 24.04 cloud-init VMs
and a fresh Kubernetes 1.35.9 cluster with Calico 3.32.2. The Ubuntu
22.04.5 host already had drivers, libvirt networks and an NFS server.
The VMs used the `ubuntu24.04` OS profile. The operator isolated
previous exports and used the lab's own names, node subnet and NFS paths.

The operator installed the 3.5.0-89 BFB on one BlueField-3 with 64 KiB
kernel pages and DOCA 3.5.0. NIC firmware 32.49.1014 remained active.
The stored 32.50.1002 update awaited a power cycle. The ARM64 sZTP client used revision
`0b3fe5e74b02a9067937d06b727fa4b6c03192ac`. Host driver installation, host reboot
persistence and the alternative ISO installation were outside this run.
Configuration backups and VM snapshots were also outside it.

## Results and deviations

**17 December 2026 · assisted run** · Guide commit `f689cca`

The operator completed steps 1–9 with the adjustments below. See [current coverage](#current-delivery) for the edition you are reading.

| Stage | Observed result | Adaptation or limit |
| --- | --- | --- |
| Package | All 55 package checksums matched on the workstation. | The operator used a local copy of the guide instead of `git clone`. Names, the node subnet and NFS paths were adapted to the lab as [2.2.1](baseline.md#221-adapt-the-files) describes. |
| Host and cluster | Both nodes were Ready. All nine networking checks passed. | The owner excluded the configuration backups and VM snapshots. Files moved through an existing operator session, not the SSH aliases. |
| BF3 access | The console and SSH host key fingerprints matched after one BFB installation. | The installation used the site `bf.cfg`. First boot showed a pending firmware update, a missing OP-TEE device and a `NetworkManager-wait-online` timeout. The operator followed [4.1.5](baseline-bf3.md#415-check-the-running-bf3-system). |
| Routing and storage | The management path reached the API and NFS. BF3 wrote the handoff marker, cp1 read it and worker1 was denied. CSI reads, writes and cleanup passed. | A temporary route selected the management interface. Handoff used NFSv4.2 and CSI used NFSv4.1. |
| Time | NTPsec confirmed synchronization 366 s after boot. | The first `ntpwait` exited 1. The repeated check passed. |
| Discovery | The client journal confirmed DHCPv4 option 143 and selection of the expected Xverse endpoint on the management interface. | The client had no preset server. The host capture of this boot showed only the request, so the journal is the evidence for the selection. |
| Provisioning | The saved Xverse exports matched the reviewed pre/post 1.0.0 scripts. All nine stages completed once. The client received acknowledgement and Xverse showed `Operational`. | `TIME_SYNC` took 264.2 s within the 600 s limit. An OpenSSH package upgrade closed SSH for 90 s and the same service start continued. The Xverse assessment flagged the join token in the pre script. The owner accepted the finding for this test. |
| Handoff | cp1 verified the record. All three nodes were Ready. BF3 released the temporary mount and retained 4 GiB of hugepages. | A separate OS reboot followed the updates. Both SF resources were available afterwards. |
| BIG-IP Next 2.4.0 | TMM on BF3 had 4/4 containers ready and both readiness gates true. Both DSSM groups were 3/3. License `Active`. | The test used a refreshed issuer key set (JWKS). The bundled keys were not exercised. |
| External HTTP | 8/8 before reboot, 8/8 after reboot and 8/8 after DHCP renewal. Each sample reached all three Ready backends. Echo bytes and Automap matched. | TMM changed IP after reboot. Each sample used the current TMM identity. The header test passed separately. |
| Service reboot | One BF3 reboot. The client skipped completed bootstrap. All required recovery checks finished within **303.19 s** of the timer start, below the 900 s limit. | This upper bound includes the delay before the management host sent the reboot request. |

**Optional checks in the same run**

| Check | Observation |
| --- | --- |
| DHCP | The address stayed the same across two renewals. |
| Certificates | All 47 short-lived certificates renewed once. |
| HTTP monitor | 197 of 240 samples passed. The other 43 requests timed out consecutively. |

**Two different timings**

- **215.37 s** separated the first sampled timeout and the next successful echo. The exact outage duration is unknown.
- **303.19 s** covered the full recovery check from the start marker through the final HTTP comparison. This is the value to compare with the 900-second limit.

---

<a id="earlier-assisted-sessions--1315-december-2026"></a>

### Scope of the results

**Traffic path** — The external SF1 representor attaches to `ovsbr1`. The internal SF1 stays off OVS bridges. The HTTP test exercised TMM and the pod network. It did not establish traffic on the physical internal SF network. Recovery assumes the other nodes and NFS stay available.

The results cover one BF3 with vanilla Kubernetes. They establish no host CPU savings, ASIC acceleration, performance gains, TLS application offload, high availability, other DPU support, RFC compliance or vendor endorsement. BFB lifecycle automation and automatic certificate enrollment are outside this guide.

---

## What local checks establish

| Local check | What it verifies |
| --- | --- |
| Package | File hashes, internal links, command order and Bash syntax |
| Kubernetes join | Handling of simulated cluster responses |
| HTTP | Interpretation of saved responses |

See [current delivery](#current-delivery) for hardware and reader trials.

<a id="progression"></a>

## Reproducing the results

**Independent reproduction** — A second tester completes steps 1–9 without undocumented corrections or coaching. This is a separate test of the guide.

1. Start with the [required Linux host](README.md#requirements). Compatible drivers may be present. Isolate any previous deployments before testing. Create both VMs, the routed network, the NFS exports and the cluster from scratch. Do not use prior disks, state or snapshots.
2. Use the same guide revision, [component versions](bom.md), client binary, unit and script versions as the reference test. Use a new attempt ID, new credentials and a fresh BF3 installation. Compare settings after removing secrets and accounting for the new cluster CA and token.
3. Pass every required check in one attempt. Preserve failures, adaptations and requests for help. If undocumented instructions were necessary, classify the attempt as assisted. Correct and version the guide before retesting.

Keep restored deployments and operator-prepared trials separate from independent reproduction. For a reader trial, note the handover point, assistance, unclear instructions and elapsed time.

### Evidence for formal tests

Keep the [artifact sources](artifact-provenance.json) with the package. For each formal test, retain the following with the results.

- Initial and final inventories, guide revision, package checksums and completion time.
- Client revision, Xverse service, script versions, delivery hashes and the hash of the redacted client configuration.
- Site profile reference and SHA-256 of the redacted profile for comparison across attempts.

For each check, keep the target, inputs, commands, UTC times, exit codes, sanitized output and verdict together. Note missing evidence and corrections. A missing result cannot establish success. Preserve failed attempts separately.

Keep raw evidence private. Never trace credentials. Share only approved, redacted logs with file sizes, SHA-256 values and a description of any redactions.

---

[↑ Top](#test-results-and-coverage) · [Overview](README.md) · [All steps](README.md#prepare-the-environment) · [References](README.md#references) · [← Bill of materials](bom.md) · [Contributors →](contributors.md)
