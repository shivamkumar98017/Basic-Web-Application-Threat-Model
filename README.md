# Basic Web Application Threat Model

A beginner-friendly cybersecurity project documenting a basic web application's architecture, trust boundaries, data flows, and potential security threats using **Microsoft Threat Modeling Tool**.

## Project Overview

Threat modeling is a structured way to identify security risks during system design. This project models a simple web application environment and reviews potential threats across its components and communication paths.

The generated report contains **43 potential threats**. In the source report, all are marked **Not Started**. This project does not claim that these threats have been exploited, tested, or mitigated.

## Objectives

- Understand the role of threat modeling in application security.
- Identify application components, data flows, and trust boundaries.
- Review potential risks using the STRIDE framework.
- Practice documenting findings and mitigation plans.

## Modeled Architecture

| Component | Role |
|---|---|
| Human User | External user interacting with the application |
| Web Application | Main application component |
| Web Service | Service-side processing component |
| SQL Database | Relational data store |
| Cloud Storage | Cloud-based storage component |
| File System | File/data storage represented in the model |

The generated report references API over TLS, generic data flow, HTTP, SQL, and TLS interactions. These are model elements, not proof of a deployed system's security configuration.

## STRIDE Threat Categories

| Category | Meaning |
|---|---|
| Spoofing | Impersonating a user, process, or system |
| Tampering | Unauthorized modification of data or code |
| Repudiation | Denying an action without sufficient evidence |
| Information Disclosure | Exposing information to unauthorized parties |
| Denial of Service | Disrupting system availability |
| Elevation of Privilege | Gaining permissions beyond those intended |

## Threat Report Summary

| Metric | Count |
|---|---:|
| Total generated threats | 43 |
| Not Started | 43 |
| Not Applicable | 0 |
| Needs Investigation | 0 |
| Mitigation Implemented | 0 |

All findings are marked **High** priority in the generated report. This is the tool-generated classification; each finding must be manually reviewed for applicability and actual risk.

Read the [Threat Model Report](Threat-Model-Report.md) for a human-readable summary of the findings.

## Repository Structure

- `README.md` — project overview and documentation.
- `Threat-Model-Report.md` — readable Markdown summary of the generated threat report.
- `LICENSE` — MIT License.
- `*.tm7` — native Microsoft Threat Modeling Tool model, when added.

## How to Review

1. Read this overview and understand the modeled components.
2. Review [Threat-Model-Report.md](Threat-Model-Report.md).
3. Decide whether each generated finding applies to the modeled design.
4. Document a mitigation, responsible owner, and verification method for applicable findings.
5. Change a threat's status only after the relevant control has been implemented and verified.

## Important Notes

- This is an educational threat-modeling exercise, not a penetration test or security certification.
- A generated threat does not automatically mean an exploitable vulnerability exists.
- The source report documents no implemented mitigations.
- Review architecture, assumptions, and external dependencies before applying findings to a real system.

## Tool

Created using **Microsoft Threat Modeling Tool**.

## License

Distributed under the [MIT License](LICENSE).
