# Vitesse — Microsoft Entra ID IAM Engineering Lab

Vitesse is a fictional fintech with 1,000 synthetic HR records across New York, Minneapolis, Phoenix and Portland. I built this lab to gain hands-on experience with enterprise identity management in Microsoft Entra ID, using PowerShell and Microsoft Graph to investigate identity data and automate directory operations. The project also supports my preparation for the SC-300 certification.

**Status:** In progress. Initial account provisioning, security group creation and identity comparison are complete. Identity exceptions must be resolved before departmental access is assigned.

## Business problem

HR and identity systems do not always contain the same information. Incorrect employee records, delayed updates or provisioning errors can leave employees without the access they need or grant access to the wrong accounts.

The goal is to establish a repeatable process for creating identities, validating them against HR records and assigning appropriate access.

## Architecture

The HR CSV represents the authoritative employee source. A separate provisioning CSV is used for the initial manual bulk import into a cloud-only Entra workforce tenant. PowerShell and Microsoft Graph are used to query the directory, automate group creation and compare identity records.

```mermaid
flowchart TD
    HR["Synthetic HR master data"] --> CSV["Provisioning CSV"]
    CSV --> ENTRA["Microsoft Entra ID"]
    PS["PowerShell + Microsoft Graph"] --> ENTRA
    HR --> REC["Identity comparison"]
    CSV --> REC
    ENTRA --> REC
    REC --> REVIEW["Review identity exceptions"]
    REVIEW -. "After validation and approval" .-> ASSIGN["Departmental access assignment"]
```

The dashed line represents work that has not yet been implemented.

## Implementation results

- Provisioned 1,000 synthetic user accounts through Entra bulk import.
- Created and verified 11 departmental security groups using PowerShell and Microsoft Graph.
- Compared the HR dataset, original provisioning file and live directory usernames.
- Identified differences that need to be investigated before assigning group membership.

| Measure | Initial baseline |
| --- | ---: |
| HR employee records | 1,000 |
| Provisioning source usernames | 1,000 |
| Live Entra accounts | 1,001 |
| Departmental security groups | 11 |
| Candidate HR-to-source username matches | 994 |
| Expected active employees absent from provisioning source | 6 |
| Unexpected identity values in provisioning source | 6 |
| Additional directory account relative to provisioning source | 1 |

## Engineering findings

The initial provisioning file and live directory usernames matched apart from one additional directory account. The provisioning file, however, did not fully match the HR dataset.

I decided to investigate these discrepancies before assigning departmental access. Matching record counts does not establish that the correct employees were provisioned, and matching usernames alone does not establish authorization. The root cause and account ownership still need to be verified.

I am using read-only queries and a preview-before-apply approach to reduce the risk of unintended directory changes.

## Technology

- Microsoft Entra ID (Free workforce tenant)
- PowerShell 7
- Microsoft Graph PowerShell SDK
- Synthetic CSV datasets
- Git and GitHub

## Engineering documentation

### Lab reports

- [Day 1 — Foundation, group automation and reconciliation](docs/labs/day-01-foundation-and-reconciliation.md)
- [Day 2 — PowerShell for IAM investigations](docs/labs/day-02-powershell-iam-investigation.md)

### Architectural decision records

- [ADR-001 — Validate identity correlation before granting access](docs/decisions/ADR-001-validate-before-provisioning.md)
- [ADR-002 — Separate preview, apply and verification](docs/decisions/ADR-002-preview-before-apply.md)

## Roadmap

- [x] Configure the tenant and provision synthetic identities.
- [x] Automate and validate departmental security group creation.
- [x] Perform the initial three-way identity comparison.
- [ ] Investigate exceptions, verify identity mappings and test approved remediation.
- [ ] Preview, pilot and verify departmental group memberships.
- [ ] Automate joiner, mover and leaver scenarios.
- [ ] Explore application SSO, Conditional Access and privileged identity management as licensing permits.
- [ ] Add tested scripts, sanitized audit evidence and operational runbooks.

## Security and scope

This is an independent learning project, not a production environment or a claim of regulatory compliance. The identities are fictional. Tenant-specific identifiers, credentials, private provisioning files, raw directory exports and unredacted screenshots are excluded from the repository. Directory changes are reviewed and tested within the lab before being applied.
