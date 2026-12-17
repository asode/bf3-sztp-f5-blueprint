<a id="contributors-support-and-distribution"></a>
<a id="contributors-ownership-and-distribution"></a>

# Contributors and Licensing

[Overview](README.md) · [All steps](README.md#prepare-the-environment) · [References](README.md#references) · [← Test results](reference-run.md)

[Support](#contributors-and-support) · [Licensing](#licensing) · [Third-party notices](#third-party-notices)

<a id="1-contributors-and-vendor-involvement"></a>
<a id="acknowledgements"></a>
<a id="connection-to-opi-and-component-ownership"></a>

## Contributors and Support

| Organization | Component and access |
| --- | --- |
| FusionLayer | [Contact FusionLayer](https://www.fusionlayer.com/contact-us) for Xverse access, the onboarding scripts and product questions. Request the approved ARM64 sZTP client from its maintainer. |
| NVIDIA | BlueField-3 hardware and DOCA |
| F5 | BIG-IP Next for Kubernetes |

Confirm support with your deployment owner. Listing a product does not imply vendor endorsement.

<a id="confirmations-before-distribution"></a>
<a id="2-ownership-licensing-and-distribution-status"></a>
<a id="private-github-review-candidate"></a>
<a id="3-private-github-review-candidate"></a>
<a id="3-package-contents"></a>
<a id="before-public-release"></a>
<a id="4-requirements-before-public-release"></a>
<a id="5-scope-of-the-current-delivery"></a>

---

## Licensing

| Item | Where to obtain it |
| --- | --- |
| Guide, examples and configuration | Licensed under the [Apache License 2.0](LICENSE). Third-party files and excerpts keep their own terms. |
| sZTP client and Xverse access | Arrange with FusionLayer and the client maintainer. See the [client delivery requirements](start-here.md#client-delivery). |
| NVIDIA image and F5 license, charts and images | Obtain separately. Check the [licensing and access requirements](bom.md#licensing-and-access) before installation. |

### Client and script distribution

- **sZTP client** — FusionLayer distributes the client under the [Apache License 2.0](https://github.com/fl-sztp/sztp-client/blob/5513d81b565541565ae362f0a3b04e943527671d/README.md#license). That license covers the client only.
- **Xverse and scripts** — Xverse is proprietary, closed-source software. Check the distribution terms for the two onboarding scripts before sharing exports.

> [!WARNING]
> The Apache License covers this guide only. It grants no rights to the sZTP client, Xverse, the onboarding scripts, the NVIDIA image or F5 software. Keep credentials, private settings and raw test evidence outside the package.

<a id="version-checks"></a>

---

## Third-party Notices

The packaged manifests include the changes below. The original licenses and notices are included unchanged.
See [Licensing](#licensing) for package distribution terms.

### Multus CNI v4.3.1

The [patch](artifacts/f5/observed/network/multus-v4.3.1/multus.patch) pins both images in the [upstream DaemonSet](https://github.com/k8snetworkplumbingwg/multus-cni/blob/v4.3.1/deployments/multus-daemonset-thick.yml) to the v4.3.1-thick digest and sets the memory request and limit to 256 MiB.

[Packaged manifest](artifacts/f5/observed/network/multus-v4.3.1/multus.yaml) · [Apache 2.0 license](licenses/multus-cni-v4.3.1-LICENSE.txt) · [NOTICE](licenses/multus-cni-v4.3.1-NOTICE.txt)

### SR-IOV network device plugin v3.11.0

The [patch](artifacts/f5/observed/network/sriovdp-v3.11.0/sriovdp.patch) pins the image digest in the [upstream DaemonSet](https://github.com/k8snetworkplumbingwg/sriov-network-device-plugin/blob/v3.11.0/deployments/sriovdp-daemonset.yaml), selects the Linux ARM64 node `bf3` and adds a toleration for the DPU taint.

[Packaged manifest](artifacts/f5/observed/network/sriovdp-v3.11.0/sriovdp.yaml) · [Apache 2.0 license and copyright notice](licenses/sriov-network-device-plugin-v3.11.0-LICENSE.txt)

---

[↑ Top](#contributors-and-licensing) · [Overview](README.md) · [All steps](README.md#prepare-the-environment) · [References](README.md#references) · [← Test results](reference-run.md)
