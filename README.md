# Liquibase VEX Repository

Self-hosted [VEX](https://www.cisa.gov/sites/default/files/2023-04/minimum-requirements-for-vex-508c.pdf)
(Vulnerability Exploitability eXchange) repository for Liquibase products.
This repository provides vulnerability assessments in
[OpenVEX](https://github.com/openvex/spec) format, following the
[Trivy VEX Repository Specification v0.1](https://github.com/aquasecurity/trivy/blob/main/docs/docs/supply-chain/vex/repo.md).

> **This repository is auto-generated.** Do not edit the VEX files directly.
> Changes will be overwritten on the next automated update.
> To add or modify assessments, submit a PR to
> [`liquibase-pro/vex/assessments.yaml`](https://github.com/liquibase/liquibase-pro/blob/master/vex/assessments.yaml)
> for Liquibase Secure, `liquibase-insights/vex/assessments.yaml` for the liquibase-platform-* images,
> or, for Liquibase Enterprise, `datical-service/vex/assessments.yaml` (the DMC image and installer),
> `protoclub/vex/assessments.yaml` (the client's GUI and CLI) and `UpdateSiteDeployer/vex/assessments.yaml`
> (the plugins the composite repository zip adds).
> See the [contributing guide](https://github.com/liquibase/liquibase-pro/blob/master/vex/CONTRIBUTING.md).

## How it fits together

```
liquibase-pro                           vex-repo                    Customer
+---------------------------+           +--------------------+      +----------------+
| vex/assessments.yaml      |           |                    |      |                |
|   (source of truth)       |           | vex-repository.json|      |  Trivy         |
|                           |           | index.json         |      |  --vex repo    |
| vex/generate-vex-repo.sh  |---------->| pkg/maven/         |----->|  (auto-fetch)  |
|                           | dispatch  |   .../vex.openvex  |      |                |
| .github/workflows/        |           |   .../vex.cdx.vex  |      +----------------+
|   vex-repo-dispatch.yml   |           |                    |
+---------------------------+           +--------------------+
```

Assessments are maintained in `liquibase-pro/vex/assessments.yaml`, and for the
liquibase-platform-* images in `liquibase-insights/vex/assessments.yaml`. When
either file changes on `main`, a GitHub Actions workflow dispatches to this
repository, regenerates all VEX content, and opens a pull request. The
Liquibase Enterprise assessments live next to the code they cover, in
`datical-service/vex/assessments.yaml`, `protoclub/vex/assessments.yaml` and
`UpdateSiteDeployer/vex/assessments.yaml`, and are picked up by a daily run.

## What is VEX?

VEX is an industry-standard format for communicating whether known
vulnerabilities actually affect a software product. When a vulnerability
scanner flags a CVE, a VEX document can declare that the CVE is
**not exploitable** in context -- for example because the vulnerable code
path is not present, or because a newer version of the dependency includes
the fix.

## How to use with Trivy

Configure Trivy to use this repository alongside (or instead of) the
default [VEX Hub](https://github.com/aquasecurity/vexhub):

```yaml
# ~/.trivy/vex/repository.yaml
repositories:
  - name: default
    url: https://github.com/aquasecurity/vexhub
    enabled: true
  - name: liquibase
    url: https://github.com/liquibase/vex-repo
    enabled: true
```

Then run Trivy with the `--vex repo` flag:

```bash
# Scan a Liquibase Docker image
trivy image --vex repo liquibase/liquibase:latest

# Scan a local Liquibase installation
trivy fs --vex repo /path/to/liquibase/

# Scan the root filesystem of a Liquibase container
trivy rootfs --vex repo /liquibase/

# Scan a Liquibase platform image
trivy image --vex repo registry.liquibase.com/liquibase-platform-api:latest

# Show suppressed vulnerabilities alongside active ones
trivy image --vex repo --show-suppressed liquibase/liquibase:latest
```

Trivy will automatically download and cache the VEX documents from this
repository, suppressing any CVEs that have been assessed as not exploitable.

### Liquibase Enterprise DMC image

Do not use `--vex repo` for the DMC image. Repository mode also applies Secure's
package documents, whose products are version-less package PURLs, so an
assessment made for Secure would hide a DMC finding at any version. Download the
DMC document and pass it alone:

```bash
curl -sSfLO https://raw.githubusercontent.com/liquibase/vex-repo/main/pkg/oci/liquibase-enterprise-dmc/vex.openvex.json
trivy image --vex vex.openvex.json --show-suppressed liquibase/liquibase-enterprise-dmc:<version>
```

## How to use with Grype

Download the OpenVEX file and configure Grype to use it:

```bash
# Download the VEX file
mkdir -p /tmp/liquibase-vex
curl -sSfL "https://raw.githubusercontent.com/liquibase/vex-repo/main/pkg/maven/org.liquibase/liquibase-core/vex.openvex.json" \
  -o /tmp/liquibase-vex/vex.openvex.json

# Scan with VEX suppression
grype liquibase/liquibase:latest --vex /tmp/liquibase-vex/vex.openvex.json
```

Or configure permanently in `~/.grype.yaml`:

```yaml
# ~/.grype.yaml
vex-documents:
  - /path/to/vex.openvex.json
ignore:
  - vex-status: not_affected
  - vex-status: fixed
```

Then every `grype` scan automatically applies the VEX suppressions.

## How to use with Docker Scout

Download the VEX file to a local directory and point Scout to it:

```bash
# Download the VEX file
mkdir -p ./vex
curl -sSfL "https://raw.githubusercontent.com/liquibase/vex-repo/main/pkg/maven/org.liquibase/liquibase-core/vex.openvex.json" \
  -o ./vex/liquibase-core.vex.json

# Scan with VEX suppression
docker scout cves --vex-location ./vex liquibase/liquibase:latest
```

## Formats available

Two VEX formats are generated for each package:

| File | Format | Purpose |
|------|--------|---------|
| `vex.openvex.json` | OpenVEX 0.2.0 | Primary format for Trivy `--vex repo` suppression. Indexed in `index.json`. |
| `vex.cdx.vex.json` | CycloneDX 1.6 | Full advisory data: CVSS ratings, CWEs, recommendations, version ranges. |

Trivy uses the OpenVEX file via the index. The CycloneDX file is provided for
consumers that need richer advisory content (severity ratings, remediation
guidance, external references).

## Repository structure

```
vex-repo/
  vex-repository.json                              # VEX Repo Spec v0.1 manifest
  index.json                                       # PURL-to-file mapping
  pkg/
    maven/
      org.liquibase/
        liquibase-core/
          vex.openvex.json                          # OpenVEX document (Trivy suppression)
          vex.cdx.vex.json                          # CycloneDX 1.6 VEX (full advisory)
    oci/
      liquibase-enterprise-dmc/
        vex.openvex.json                            # OpenVEX document for the Enterprise DMC image
        vex.cdx.vex.json                            # CycloneDX 1.6 VEX (full advisory)
  enterprise/                                       # download only, not in index.json
    dmc-installer/
      vex.openvex.json                              # OpenVEX document for the Enterprise DMC installer
      vex.cdx.vex.json                              # CycloneDX 1.6 VEX (full advisory)
    composite-repo/
      vex.openvex.json                              # OpenVEX document for the Enterprise composite repository zip
      vex.cdx.vex.json                              # CycloneDX 1.6 VEX (full advisory)
    client-installer/
      vex.openvex.json                              # OpenVEX document for the Enterprise client installers
      vex.cdx.vex.json                              # CycloneDX 1.6 VEX (full advisory)
```

| File | Purpose |
|------|---------|
| `vex-repository.json` | Repository manifest required by the VEX Repo Spec. Declares the repository name, spec version, download location, and update interval (24h). |
| `index.json` | Maps package PURLs to their VEX document paths. Trivy uses this to locate the correct VEX file for a given package. |
| `pkg/.../vex.openvex.json` | OpenVEX document containing all vulnerability assessments for `pkg:maven/org.liquibase/liquibase-core`. Used by Trivy for suppression. |
| `pkg/.../vex.cdx.vex.json` | CycloneDX 1.6 VEX document with full advisory fields (ratings, recommendations, CWEs). |

## Current assessments

The following vulnerabilities are currently assessed:

| CVE | Package | Status | Justification |
|-----|---------|--------|---------------|
| CVE-2022-0839 / GHSA-jvfv-hrrc-6q72 | org.liquibase:liquibase-core | not_affected | vulnerable_code_not_present |
| CVE-2014-8180 | com.liquibase.ext:liquibase-commercial-mongodb | not_affected | component_not_present |
| CVE-2022-0839 | com.liquibase:liquibase-license-utility | not_affected | component_not_present |
| CVE-2023-36415 | com.azure:azure-identity | not_affected | vulnerable_code_not_present |
| CVE-2024-35255 | com.azure:azure-identity | not_affected | vulnerable_code_not_present |
| CVE-2024-35255 | com.microsoft.azure:msal4j | not_affected | vulnerable_code_not_present |
| CVE-2024-45394 | com.instaclustr:cassandra-driver-kerberos | not_affected | component_not_present |
| CVE-2025-59250 | com.microsoft.sqlserver:mssql-jdbc | not_affected | vulnerable_code_not_present |
| CVE-2022-40897 | setuptools (GraalVM Python) | not_affected | vulnerable_code_not_in_execute_path |
| CVE-2024-6345 | setuptools (GraalVM Python) | not_affected | vulnerable_code_not_in_execute_path |
| CVE-2025-47273 | setuptools (GraalVM Python) | not_affected | vulnerable_code_not_in_execute_path |
| CVE-2026-33870 | io.netty:netty-codec-http | not_affected | vulnerable_code_not_in_execute_path |
| CVE-2026-33871 | io.netty:netty-codec-http2 | not_affected | vulnerable_code_not_in_execute_path |
| GHSA-2m67-wjpj-xhg9 | tools.jackson.core:jackson-core | not_affected | vulnerable_code_not_in_execute_path |
| CVE-2026-111497 | com.aayushatharva.brotli4j:brotli4j 1.16.0 (Enterprise DMC) | not_affected | vulnerable_code_not_in_execute_path |
| CVE-2026-111497 | com.aayushatharva.brotli4j:native-linux-x86_64 1.16.0 (Enterprise DMC) | not_affected | vulnerable_code_not_in_execute_path |
| CVE-2026-111497 | com.aayushatharva.brotli4j:service 1.16.0 (Enterprise DMC) | not_affected | vulnerable_code_not_in_execute_path |
| CVE-2026-111497 | com.aayushatharva.brotli4j:brotli4j 1.16.0 (Enterprise DMC installer) | not_affected | vulnerable_code_not_in_execute_path |
| CVE-2026-111497 | com.aayushatharva.brotli4j:native-linux-x86_64 1.16.0 (Enterprise DMC installer) | not_affected | vulnerable_code_not_in_execute_path |
| CVE-2026-111497 | com.aayushatharva.brotli4j:service 1.16.0 (Enterprise DMC installer) | not_affected | vulnerable_code_not_in_execute_path |
| CVE-2020-9547 | com.fasterxml.jackson.core:jackson-databind 2.4.1 (Enterprise composite repository) | not_affected | vulnerable_code_cannot_be_controlled_by_adversary |
| CVE-2020-9547 | com.fasterxml.jackson.core:jackson-databind 2.7.4 (Enterprise composite repository) | not_affected | vulnerable_code_cannot_be_controlled_by_adversary |
| CVE-2020-9548 | com.fasterxml.jackson.core:jackson-databind 2.4.1 (Enterprise composite repository) | not_affected | vulnerable_code_cannot_be_controlled_by_adversary |
| CVE-2020-9548 | com.fasterxml.jackson.core:jackson-databind 2.7.4 (Enterprise composite repository) | not_affected | vulnerable_code_cannot_be_controlled_by_adversary |

## Verifying VEX documents manually

```bash
# Inspect the OpenVEX document
jq '.statements[] | {vuln: .vulnerability.name, status, justification}' \
  pkg/maven/org.liquibase/liquibase-core/vex.openvex.json

# Inspect the CycloneDX VEX document
jq '.vulnerabilities[] | {id, status: .analysis.state, justification: .analysis.justification}' \
  pkg/maven/org.liquibase/liquibase-core/vex.cdx.vex.json

# Verify OpenVEX with vexctl (requires vexctl installed)
vexctl verify pkg/maven/org.liquibase/liquibase-core/vex.openvex.json
```

## How this repository is updated

This repository is auto-generated from
[`vex/assessments.yaml`](https://github.com/liquibase/liquibase-pro/blob/master/vex/assessments.yaml)
in the liquibase-pro repository. The update flow:

1. A change to `assessments.yaml` is merged to `master` in liquibase-pro
2. The [`vex-repo-dispatch.yml`](https://github.com/liquibase/liquibase-pro/blob/master/.github/workflows/vex-repo-dispatch.yml) workflow triggers
3. It dispatches to this repository's [`update-vex.yaml`](.github/workflows/update-vex.yaml) workflow
4. That workflow sparse-checkouts `liquibase-pro/vex/`, runs `generate-vex-repo.sh`, validates the output, and opens a PR

The liquibase-platform-* images follow the same flow from `liquibase-insights`: its `vex-repo-dispatch.yml` triggers the same workflow, which also checks out `liquibase-insights/vex/`, generates those statements scoped to the four platform images (as published to both `ghcr.io/liquibase` and `registry.liquibase.com`), and merges them in before validating. If the insights run fails, the workflow warns and republishes the last published insights documents, so a broken insights input never holds back the Secure update.

Liquibase Enterprise gets one document per deliverable, each scoped to that deliverable and to the package version each assessment names, so a statement never applies to another product or to another version of the package:

| Deliverable | Document | Product | Source |
|---|---|---|---|
| DMC image (Docker Hub `liquibase/liquibase-enterprise-dmc`, `ghcr.io/datical/liquibase-enterprise-dmc`) | `pkg/oci/liquibase-enterprise-dmc/` | the image in both registries; download the file and pass it with `--vex` (not `--vex repo`, which also applies Secure's package documents) | `datical-service/vex/assessments.yaml` |
| DMC installer | `enterprise/dmc-installer/` (download only) | `pkg:generic/liquibase-enterprise/dmc-installer` | the same file |
| Composite repository zip | `enterprise/composite-repo/` (download only) | `pkg:generic/liquibase-enterprise/composite-repo` | `UpdateSiteDeployer/vex/assessments.yaml` and `protoclub/vex/assessments.yaml` together: the zip is assembled from the client's GUI and CLI and the plugins UpdateSiteDeployer adds |
| Client installers | `enterprise/client-installer/` (download only) | `pkg:generic/liquibase-enterprise/client-installer` | `protoclub/vex/assessments.yaml` |

Trivy applies a product-and-subcomponent statement only to container images, so in the installer and composite documents each statement also names the versioned package as a product. Those statements would clear that package version anywhere, so their documents live in `enterprise/<deliverable>/`, outside `pkg/` and the index: neither `trivy --vex repo` nor the CI scans that merge every `pkg/` document apply them. Download the deliverable's `vex.openvex.json` and pass it with `--vex` to a scan of the unpacked zip or the installed product (`trivy rootfs --vex vex.openvex.json <folder>`); a downloaded file applies to any scan it is passed to, so pass it only to that deliverable's scan: each document is valid only for its own deliverable, and each statement in it only for the package version it names. The client installers' document appears with the first entry in `protoclub/vex/assessments.yaml`.

A deliverable built from several repositories gets one document from all their assessments; a source whose file has no entry yet adds nothing, and a deliverable with no assessment in any source has no document. The same CVE and package version assessed in two sources stops that deliverable's generation, so two statements never disagree.

The Enterprise sources cannot dispatch here, so the workflow also runs daily and regenerates only when the `vex/` folder of one of them differs from the one the last publish used. If a deliverable's generation fails, the workflow republishes that deliverable's last published documents, publishes everything else, and then fails so the failure is reported.

The workflow can also be triggered manually via `workflow_dispatch`.

## References

- [VEX Repository Specification v0.1](https://github.com/aquasecurity/trivy/blob/main/docs/docs/supply-chain/vex/repo.md)
- [OpenVEX Specification](https://github.com/openvex/spec)
- [Trivy VEX documentation](https://aquasecurity.github.io/trivy/latest/docs/supply-chain/vex/)
- [CISA VEX Minimum Requirements](https://www.cisa.gov/sites/default/files/2023-04/minimum-requirements-for-vex-508c.pdf)
- [Contributing assessments](https://github.com/liquibase/liquibase-pro/blob/master/vex/CONTRIBUTING.md)

## License

This repository is licensed under the Apache License, Version 2.0.
See [LICENSE](LICENSE) for the full text.
