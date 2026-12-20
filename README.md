<div align="center">
  <img src="assets/research-banner.svg" alt="Muted Cybersecurity — security research" width="100%">

  # Security research

  **Verified findings · private reporting · coordinated publication**

  [Español](README.es.md)
</div>

Muted Cybersecurity studies security boundaries in open source software and works with maintainers to validate findings and coordinate fixes. This repository is a public record of **published** work. It does not contain active private reports, exploit code, or unpublished technical details.

## Published advisory credits

| Project | Advisory | Public credit |
| --- | --- | --- |
| Apache Pinot | [CVE-2026-148700](https://www.cve.org/CVERecord?id=CVE-2026-148700) | Finder |
| ISC Stork | [CVE-2026-112196](https://www.cve.org/CVERecord?id=CVE-2026-112196) | Reporter |
| Apache APISIX | [CVE-2026-124726](https://www.cve.org/CVERecord?id=CVE-2026-124726) | Reporter |
| Apache Storm | [CVE-2026-124496](https://www.cve.org/CVERecord?id=CVE-2026-124496) | Finder |
| Apache Storm | [CVE-2026-124495](https://www.cve.org/CVERecord?id=CVE-2026-124495) | Finder |
| Apache OFBiz | [CVE-2026-114277](https://www.cve.org/CVERecord?id=CVE-2026-114277) | Reporter |
| Apache OFBiz | [CVE-2026-114233](https://www.cve.org/CVERecord?id=CVE-2026-114233) | Reporter |
| Apache Syncope | [CVE-2026-113511](https://www.cve.org/CVERecord?id=CVE-2026-113511) | Finder |
| pgAdmin 4 | [CVE-2026-116250](https://www.cve.org/CVERecord?id=CVE-2026-116250) | Finder |
| Kubeflow Pipelines | [CVE-2026-118759](https://github.com/advisories/GHSA-wg5q-x4j9-qm54) | Independent report acknowledged |
| File Browser | [GHSA-g2q5-r6ch-v25f](https://github.com/gtsteffaniak/filebrowser/security/advisories/GHSA-g2q5-r6ch-v25f) | Reporter |
| Wagtail | [GHSA-jrgm-fhgv-hmj9](https://github.com/wagtail/wagtail/security/advisories/GHSA-jrgm-fhgv-hmj9) | Reporter |
| Teable | [GHSA-4rch-rfjf-6m86](https://github.com/teableio/teable/security/advisories/GHSA-4rch-rfjf-6m86) | Reporter |
| Teable | [GHSA-w677-p6hx-85vw](https://github.com/teableio/teable/security/advisories/GHSA-w677-p6hx-85vw) | Reporter |

The advisory pages are the source of truth for impact, affected versions, fixes, and credit. We update this list only after an advisory is public and the credit is visible. The Kubeflow entry acknowledges an independent report, not initial discovery.

Read the [public research notes](docs/public-records.md) for a short, non-operational summary of each record.

## How we work

1. Establish the affected trust boundary and verify the behavior in an isolated environment.
2. Report privately through the project's preferred security channel.
3. Share concise reproduction evidence and retest proposed changes when invited.
4. Follow the maintainer's disclosure timeline. Publish only after coordination.

Read the [research approach](docs/research-approach.md) for more detail. For a reusable report structure, see our [disclosure templates](https://github.com/MutedCybersecurity/disclosure-templates).

## Contact

Security teams and maintainers can reach us at **[cybersec@mut3dcybersecurity.com](mailto:cybersec@mut3dcybersecurity.com)**. Please avoid posting undisclosed vulnerability details in a public issue or pull request.

Website: [mut3dcybersecurity.com](https://mut3dcybersecurity.com/) · GitHub: [@MutedCybersecurity](https://github.com/MutedCybersecurity)

## Scope of this repository

This is a curated portfolio of public records, not a vulnerability database or a claim of exclusive discovery. Credit type and wording follow each upstream advisory. Corrections to public links or attribution are welcome through a pull request; send sensitive material privately by email.

Original text and artwork in this repository are available under the [MIT License](LICENSE). Third-party advisory content remains with its respective authors.
