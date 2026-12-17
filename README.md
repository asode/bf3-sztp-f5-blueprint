<a id="bluefield-3-onboarding-with-sztp-and-big-ip-next"></a>

# Automated BlueField-3 Onboarding for Kubernetes with sZTP and F5 BIG-IP Next

> [!NOTE]
> **Work in progress.** This repository is still being developed. The blueprint will be published in the [Open Programmable Infrastructure (OPI) project](https://github.com/opiproject) on GitHub.

**[Start with step 1 →](start-here.md)** · [All steps](#prepare-the-environment) · [References](#references)

[Architecture](#architecture) · [Machine roles](#reference-deployment) · [Requirements](#requirements) · [Results](reference-run.md)

## Use case

Platform teams deploying Kubernetes applications need a consistent way to provision data processing units (DPUs) and manage application traffic. Configuring each DPU manually takes time and increases the risk of configuration errors as deployments grow.

Moving traffic processing to a DPU can free host CPU resources for application workloads.

This blueprint demonstrates how to automate NVIDIA BlueField-3 (BF3) onboarding and run HTTP load balancing on the DPU using F5 BIG-IP Next for Kubernetes.

### What you will achieve

- **Automate DPU provisioning.** After you prepare and activate the device, the Secure Zero Touch Provisioning (sZTP) client retrieves and runs the onboarding scripts from FusionLayer Xverse.
- **Integrate with Kubernetes.** Automatically configure networking and join BlueField-3 to the intended cluster as a worker node.
- **Offload HTTP load balancing.** Distribute incoming HTTP requests across application pods using F5 BIG-IP Next on BlueField-3.
- **Verify service recovery.** Confirm that the service recovers after a DPU reboot without repeating onboarding.

<a id="project-background"></a>
<a id="what-you-will-build"></a>

---

## Architecture

```mermaid
flowchart TB
  accTitle: BlueField-3 onboarding and HTTP traffic on one physical server
  accDescr: BF3 discovers Xverse via DHCPv4 option 143, fetches its configuration and joins Kubernetes. An operator on cp1 verifies the handoff on NFS before deploying F5. HTTP requests reach TMM on BF3 through the virtual IP and continue to three application pods on worker1.
  X["Xverse<br/>sZTP bootstrap service"]
  M["Management services<br/>DHCPv4 option 143<br/>DNS and NTP"]
  T["External HTTP test client"]
  subgraph H["Physical server"]
    D["BlueField-3 PCIe card<br/>Arm OS and sZTP client<br/>Kubernetes worker<br/>F5 TMM and service VIP"]
    W["worker1 VM<br/>F5 control components<br/>3 application pods"]
    C["cp1 VM<br/>Kubernetes control plane"]
    N["NFS server<br/>Handoff share<br/>F5 storage share"]
  end
  X <-.->|"Onboarding scripts,<br/>configuration and<br/>status reports over HTTPS"| D
  M -.- D
  D <-->|"HTTP via VIP"| T
  D <-->|"HTTP over the<br/>pod network"| W
  W -. "TMM configuration" .-> D
  D -.-|"Kubernetes API"| C
  W -.-|"Kubernetes API"| C
  D -. "Writes handoff.json" .-> N
  C -. "Operator reads<br/>handoff.json" .-> N
  W <-.->|"F5 persistent<br/>storage"| N
```

Dotted lines show provisioning, control and storage. Solid lines show HTTP traffic.

### How it works

#### Prepare the device and activate it · steps 4–5

Install the sZTP client, configuration, certificates and private key on BF3, verify DHCP discovery and activate the registered device in Xverse.

#### Follow the automated onboarding · step 5

In the tested setup, the sZTP client starts when BF3 boots. It discovers the Xverse bootstrap server through DHCPv4 option 143 and downloads the onboarding scripts and configuration over HTTPS.

The scripts configure networking and automatically add the DPU to the Kubernetes cluster as a worker. They save a preparation record (`handoff.json`) on shared Network File System (NFS) storage. Automated onboarding ends when Xverse acknowledges the client’s completion report.

#### Verify the handoff and integrate F5 · steps 5–7

On `cp1`, confirm that BF3 has joined the intended cluster and is `Ready`. Match `handoff.json` to the device, cluster and run.

Install the cluster dependencies and verify that Kubernetes lists both BF3 network interfaces as allocatable before deploying F5 BIG-IP Next for Kubernetes.

F5 components use persistent storage provided by the NFS server to retain data across pod restarts and replacements.

#### Follow an HTTP request · steps 8–9

F5 separates its control plane from its data plane. The control components on the `worker1` virtual machine manage traffic policies and configure the Traffic Management Microkernel (TMM), F5’s traffic processing engine.

TMM applies those policies on BlueField-3.

External clients send HTTP requests to the service’s virtual IP address (VIP). TMM forwards each request over the Kubernetes pod network to one of the three application pods on `worker1`.

### Reference deployment

The [assisted deployment](reference-run.md#what-the-lab-established) used one physical server for both virtual machines (VMs) and the BF3 card. The table maps the names in this guide to the [Kubernetes node names](start-here.md#required-kubernetes-node-names) you will see in cluster output.

| Name in the instructions | Where you work |
| --- | --- |
| Host | Physical server providing KVM, routing and NFS. It stays outside Kubernetes. |
| `cp1` | Control plane VM. Run Kubernetes and Helm commands here. Kubernetes lists it as `k8s-cp1`. |
| `worker1` | VM running the F5 control components and application pods. Kubernetes lists it as `k8s-worker1`. |
| BF3 | The card’s Arm OS. Run client commands and reboot the card here. Kubernetes lists it as `bf3`. |
| `tgen` | External Linux client that sends HTTP requests and times recovery. |
| Workstation | Your computer for preparing files and using the Xverse web interface. |

Xverse and `tgen` run separately. This layout provides no high availability.

**Other layouts.** Only the single-host layout was tested. If you place the VMs or BF3 on separate servers, adapt networking, routing, firewall rules and NFS access. Verify connectivity between nodes and manage BF3 from its host.

---

## Requirements

- Start with Ubuntu Server already installed on an x86-64 host with a BlueField-3 card. Confirm management connectivity and SSH access with sudo privileges. See the [host and guest versions](bom.md#hardware-and-virtual-machines) before choosing images.
- Hardware-assisted virtualization (Intel VT-x or AMD-V) must be enabled on the VM host.
- Reserve the management and test networks and an external HTTP client.
- Arrange [DHCPv4 option 143](start-here.md#123-arrange-dhcpv4-option-143) for discovery. Leave the client's server address unset.
- Obtain the sZTP client and access to the **BIG-IP Next for Kubernetes (DPU)** service in FusionLayer Xverse.
- Obtain the F5 software, credentials and license. Check [F5 access and licensing](bom.md#licensing-and-access).
- You need Linux, virtualization, networking, NFS and Kubernetes administration skills.

**Recommended** — Have a local or out-of-band management console available to recover the host if SSH access is lost.

> [!WARNING]
> **Before installing the BF3 OS** — Confirm the target card and your authorization. Verify access to its console through RShim. Installing the BlueField boot bundle (BFB) replaces the card’s operating system.

<a id="follow-the-full-reproduction-path"></a>

---

## Deployment

<a id="choose-your-starting-point"></a>

Start with the [package check](start-here.md#11-verify-the-package-and-create-the-private-directory) and follow steps 1–9 in order.

**Run on** names the machine. **Expected result** tells you what to look for.

Use **Verify** in steps 1–7 and **Expected results** in steps 8–9. Stop if a required check fails or you cannot confirm it when due.

### Prepare the environment

| Step | Task | Outcome |
| --- | --- | --- |
| 1 | [Prepare the run](start-here.md) | Package verified, resources allocated and private settings started |
| 2 | [Configure the host and build the VMs](baseline.md) | Two new or verified VMs, routing and NFS |
| 3 | [Build Kubernetes](baseline-cluster.md) | Two nodes with verified connectivity and DNS |
| 4 | [Prepare BlueField](baseline-bf3.md) | BF3 OS installed, NFS access and certificates verified, sZTP client installed and stopped |

### Deploy the service

| Step | Task | Outcome |
| --- | --- | --- |
| 5 | [Onboard BlueField-3 with sZTP](onboarding.md) | DHCP discovery and authenticated provisioning complete, BF3 `Ready` and handoff verified on `cp1` |
| 6 | [Install cluster dependencies](cluster-deployment.md) | Networking, storage and certificates ready. Kubernetes reports both BF3 Scalable Functions (SFs) in `capacity` and `allocatable`. |
| 7 | [Deploy the F5 service](f5-deployment.md) | License `Active`, TMM ready on BF3 and service ready for external traffic tests |

---

## Validation

| Step | Task | Outcome |
| --- | --- | --- |
| 8 | [Verify HTTP](validation.md) | All eight initial requests return HTTP 200 with the expected content. The sample covers all three application pods, with up to 30 additional requests if needed. |
| 9 | [Verify BF3 reboot recovery](recovery-validation.md) | All [recovery](recovery-validation.md#verify) checks pass within 900 seconds, including a fresh HTTP test. BF3 reboots once and skips completed onboarding. |

[Assisted deployment results](reference-run.md#results-and-deviations) · Hardware test on 17 December 2026

<a id="keep-these-references-nearby"></a>

## References

[Bill of materials](bom.md) · [Test results](reference-run.md) · [Who runs each phase](start-here.md#who-runs-each-phase) · [Contributors and licensing](contributors.md)

Licensed under the [Apache License 2.0](LICENSE).

Guide version `2026-12-17.18`

---

[↑ Top](#automated-bluefield-3-onboarding-for-kubernetes-with-sztp-and-f5-big-ip-next) · [All steps](#prepare-the-environment) · [References](#references) · **[Start with step 1 →](start-here.md)**
