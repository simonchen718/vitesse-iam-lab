# Vitesse — Microsoft Entra ID IAM Engineering Lab

A personal, production-inspired identity and access management lab for a fictional fintech with **1,000 synthetic HR employee records**. The project demonstrates a controlled approach to identity provisioning, PowerShell automation, identity reconciliation and access governance in Microsoft Entra ID, aligned with the Microsoft SC-300 learning objectives.

> **Project status:** In progress. Group creation and identity reconciliation are complete for the initial checkpoint. Identity remediation and group membership provisioning are pending.

## Business problem

Vitesse operates across New York, Minneapolis, Phoenix and Portland. The organization needs a consistent way to create employee identities, validate HR-to-directory data, and assign appropriate departmental access without granting privileges to unverified accounts.

## Architecture

The lab uses a simulated, authoritative HR dataset, a separately prepared provisioning CSV and a cloud-only Entra workforce directory. The initial CSV import is manual; PowerShell and Microsoft Graph automate directory operations and validation.

```mermaid
flowchart TD
    HR["Synthetic HR master data"] --> CSV["Prepare provisioning CSV"]
    CSV --> ENTRA["Microsoft Entra ID<br/>Workforce tenant"]
    PS["PowerShell + Microsoft Graph"] --> ENTRA
    HR --> REC["Three-way identity reconciliation"]
    CSV --> REC
    ENTRA --> REC
    REC --> REVIEW["Review identity exceptions"]
    REVIEW -. "After validation and approval" .-> ASSIGN["Departmental group membership"]
```

The dashed operation is planned, not completed.

## Initial checkpoint — December 28, 2026

| Measure | Observed result |
| --- | ---: |
| HR employee records | 1,000 |
| Provisioning source usernames | 1,000 |
| Live Entra accounts | 1,001 |
| Departmental security groups created and validated | 11 |
| Candidate HR-to-source username matches | 994 |
| Expected active employees absent from source | 6 |
| Unexpected employee-like identities present in source | 6 |
| Extra directory account relative to source | 1 |
| Bulk membership assignments in this lab | 0 |

The original provisioning source matched the current directory usernames, apart from one additional directory account. However, the original source did not fully match HR. This isolated a discrepancy upstream of the initial import. Its precise source/version cause and account ownership remain under investigation.

## Engineering evidence

- [Day 1 lab report: foundation, group automation and reconciliation](docs/labs/day-01-foundation-and-reconciliation.md)
- [ADR-001: Require verified identity correlation before granting access](docs/decisions/ADR-001-validate-before-provisioning.md)
- [ADR-002: Separate preview, apply and verification](docs/decisions/ADR-002-preview-before-apply.md)

## Technology

- Microsoft Entra ID (personal Free workforce tenant)
- PowerShell 7
- Microsoft Graph PowerShell SDK (Groups and Users modules)
- Synthetic CSV datasets
- Git and GitHub for versioned project documentation

Reusable scripts and sanitized sample data will be added after review and testing. No private provisioning files or live directory exports are published.

## Roadmap

- [x] Configure the lab tenant and provision synthetic identities
- [x] Create and verify 11 departmental security groups
- [x] Perform three-way identity reconciliation and isolate source discrepancies
- [ ] Classify unexpected accounts, validate stable identifiers and document remediation
- [ ] Pilot approved identity remediation and revalidate
- [ ] Generate a membership preview, pilot assignments and verify results
- [ ] Test joiner, mover and leaver scenarios
- [ ] Explore Conditional Access, access reviews and privileged identity management as licensing permits
- [ ] Add reviewed automation, sanitized audit evidence and reproducible runbooks

## Security and scope

This is an independent training project, not a production deployment, a real company, an employer system, or a claim of regulatory compliance. The dataset is fictional. Tenant-specific identifiers, temporary passwords, tokens, private user exports and unredacted screenshots are excluded. Any future write operation will require review, testing and explicit approval within the lab.

See the [SC-300 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-300) for the certification objectives that inform the project.
