# Day 1 — Tenant foundation, group automation and identity reconciliation

**Date:** December 28, 2026  
**Status:** Group automation verified; reconciliation finding isolated; remediation pending.

## Objective

Create consistent departmental security groups in a personal Entra workforce lab and determine whether the actual directory is suitable for automated group membership provisioning. The HR master dataset is the authoritative source for employment and department information.

## Implementation

### Environment and identity provisioning

- A synthetic workforce of 1,000 employees was prepared for a fictitious fintech.
- An Entra ID Free workforce tenant was configured and the lab accounts provisioned through a Microsoft CSV import workflow.
- The fictional HR email suffix was translated to the lab's available Entra UPN domain. The domain difference was expected; it did not by itself indicate a failed import.
- PowerShell 7.6.6 LTS and Microsoft.Graph.Groups and Microsoft.Graph.Users 2.42.0 were installed on macOS.
- Interactive delegated Microsoft Graph authentication was used with a process-scoped context. Read scopes were used for discovery; group write permission was requested for the approved creation exercise.

### Departmental group creation

I created the first group, `SG-VIT-PaymentsOps`, using a single documented Graph cmdlet. I then used an ordered mapping of group names to departments and a PowerShell `foreach` loop to create the remaining ten groups. The loop queried existing groups, skipped existing names, warned on multiple matches, and supported a preview/apply mode.

| Security group | Department |
| --- | --- |
| SG-VIT-Executive | Executive |
| SG-VIT-Finance | Finance |
| SG-VIT-Engineering | Engineering |
| SG-VIT-Product | Product |
| SG-VIT-PaymentsOps | Payments Operations |
| SG-VIT-CustomerSuccess | Customer Success |
| SG-VIT-RiskFraud | Risk and Fraud |
| SG-VIT-ComplianceLegal | Compliance and Legal |
| SG-VIT-ITSecurity | IT and Security |
| SG-VIT-People | People |
| SG-VIT-SalesPartnerships | Sales and Partnerships |

**Observed verification:** All eleven security groups existed. The queried properties showed security enabled, mail disabled, empty group types and role assignability unset, consistent with the intended ordinary assigned security groups. No group membership provisioning was performed.

## Identity inventory

| HR employment status | Count |
| --- | ---: |
| Active | 940 |
| Leave | 10 |
| Prehire | 20 |
| Terminated | 30 |
| **Total** | **1,000** |

The first complete directory retrieval returned 1,001 accounts, 948 enabled and 53 disabled. These totals alone do not establish that active HR employees have enabled, correctly correlated accounts.

## Three-way reconciliation

I extracted expected HR usernames using the documented lab domain substitution, then compared those with the original provisioning CSV and the actual Entra UPNs. The original file yielded 1,000 nonblank usernames, with no duplicate username groups detected. I retained only the username values for comparison rather than displaying temporary passwords.

Representative PowerShell excerpts (the comparison variables are assumed to have been populated and validated in the lab):

```powershell
$entraUsers = Get-MgUser -All -Property "id,displayName,userPrincipalName,userType,department,jobTitle,employeeId,accountEnabled,officeLocation"

$sourceDifferences = @(Compare-Object -ReferenceObject $expectedUPNs -DifferenceObject $originalUPNs)

$directoryDifferences = @(Compare-Object -ReferenceObject $originalUPNs -DifferenceObject $entraUsers.UserPrincipalName)
```

| Comparison | Reference-only | Difference-only |
| --- | ---: | ---: |
| Expected HR UPNs vs. provisioning source | 6 | 6 |
| Provisioning source vs. live Entra | 0 | 1 |
| Expected HR UPNs vs. live Entra | 6 | 7 |

**Finding:** All 1,000 usernames from the provisioning source were represented in Entra, but the source itself contained six missing expected active employee identities and six unexpected employee-like identities. The HR-to-source match rate was 99.4% (994/1,000), based on candidate UPN matches, not verified employee-to-account ownership.

The missing employees affected Customer Success (3), Engineering (1), Product (1) and Payments Operations (1). All six unexpected employee-like accounts had a directory department of Payments Operations. Their ownership, account status and authorization require confirmation. The one additional directory account outside the original CSV also requires classification.

All 1,001 directory records reported blank employee IDs. This limits stable identity correlation; the CSV template did not include the employee ID attribute. The actual source-generation/version cause of the six discrepancies is still under investigation.

## Troubleshooting and learning

| Symptom | Investigation and corrective action |
| --- | --- |
| File import requested a missing path | Cancelled the incomplete prompt, set the path, verified it with Test-Path, then imported the CSV. |
| Group count remained one after a successful preview | Set the apply flag but had not rerun the loop. Re-executed the apply run and verified all eleven groups. |
| Username property extraction failed | Inspected the actual CSV header and avoided wildcard-sensitive bracket handling by using direct property access. Confirmed 1,000 UPNs and zero blanks. |
| Successful import appeared to imply correct user provisioning | Compared HR, provisioning source and actual directory to isolate the upstream discrepancy. |
| Latest unexpected-account report showed blank user type and enabled state | Marked the attributes unknown and deferred action pending a fresh query with the required properties. |

## Decision and outcome

I paused membership provisioning because existence in Entra does not establish employment, ownership or eligibility. Assigning groups based on the department attribute alone could grant access to unexpected identities. I did not automatically delete, rename, disable, replace or assign employee IDs to the exception accounts.

## Next checkpoint

1. Re-query required account attributes and classify the additional directory identity.
2. Validate missing and unique HR identifiers and investigate the source/version mismatch.
3. Establish verified employee-to-directory-object correlation and prepare a reviewed remediation plan.
4. Pilot and verify approved changes.
5. Generate a membership plan, validate eligibility, pilot assignments, and record audit evidence.

## References

- [Microsoft Learn — New-MgGroup](https://learn.microsoft.com/en-us/powershell/module/microsoft.graph.groups/new-mggroup)
- [Microsoft Learn — Get-MgGroup](https://learn.microsoft.com/en-us/powershell/module/microsoft.graph.groups/get-mggroup)
- [Microsoft Learn — Get-MgUser](https://learn.microsoft.com/en-us/powershell/module/microsoft.graph.users/get-mguser)
- [Microsoft Learn — Compare-Object](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/compare-object)
- [Microsoft Learn — Graph PowerShell authentication](https://learn.microsoft.com/en-us/powershell/microsoftgraph/authentication-commands)
