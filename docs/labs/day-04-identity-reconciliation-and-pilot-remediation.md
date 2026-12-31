# Identity reconciliation and pilot remediation

**Date:** December 31, 2026  
**Project:** Vitesse IAM Lab (fictional fintech)  
**Status:** Initial reconciliation completed; one account disabled and verified; remaining remediation pending.

## Business problem

The initial Vitesse provisioning file contained 1,000 usernames, but the HR master dataset and the live Entra directory did not fully align. Before assigning departmental access, I needed to distinguish legitimate directory exceptions from missing workforce identities and accounts with no matching HR record.

The goal was to establish which discrepancies required action and test a reversible remediation on one synthetic account before applying changes more broadly.

## Findings

| Check | Observed result |
| --- | ---: |
| HR employee records | 1,000 |
| Duplicate HR employee ID groups | 0 |
| HR records with missing employee IDs | 0 |
| Active HR records | 940 |
| Leave / prehire / terminated HR records | 10 / 20 / 30 |
| Original provisioning usernames | 1,000 |
| Blank original provisioning usernames | 0 |
| Live Entra directory accounts at reconciliation | 1,001 |
| Entra accounts missing an employee ID at reconciliation | 1,001 |
| Provisioning usernames absent from Entra | 0 |
| Additional directory username relative to provisioning | 1 (tenant administrator) |
| Candidate HR-to-provisioning username matches | 994 |
| Expected HR usernames absent from provisioning | 6 |
| Unexpected provisioned usernames absent from HR | 6 |
| Unexpected accounts enabled before remediation | 6 |
| Unexpected accounts disabled and verified | 1 |
| Remaining unexpected accounts pending remediation | 5 |
| Missing active workforce identities pending provisioning | 6 |

The 1,001-account directory count was expected: it included the personal tenant administrator account alongside the 1,000 provisioned workforce-like identities. The administrator was classified as an authorized non-HR exception and excluded from workforce remediation.

The six missing and six unexpected usernames were a separate discrepancy upstream of the directory import. All original provisioning usernames existed in Entra. The exact origin of the mismatch (for example, a provisioning source revision or a pilot dataset) has not been established.

## Investigation

### HR data quality

I reloaded the HR CSV into PowerShell and verified its record count. I checked for duplicate and missing employee IDs, then summarized employment status. The HR data passed these initial completeness and uniqueness checks. This did not establish that the IDs were accurate in the destination system.

Representative read-only queries:

```powershell
$hrUsers.Count

($hrUsers | Group-Object employeeId | Where-Object Count -gt 1).Count

($hrUsers | Where-Object {
    [string]::IsNullOrWhiteSpace($_.employeeId)
}).Count

$hrUsers | Group-Object employmentStatus | Select-Object Name, Count
```

### Three-way identity reconciliation

The investigation compared three sources:

1. The synthetic HR master dataset.
2. The original bulk-provisioning file.
3. The current Microsoft Entra ID directory, retrieved through Microsoft Graph PowerShell.

The Entra employee ID attribute was missing on all retrieved accounts. Rather than assume a stable HR-to-directory identifier was available, I compared usernames as candidate correlation keys. The HR work email uses a fictional domain, so I extracted the local parts of both username lists to compare them.

During extraction, `Select-Object -ExpandProperty` did not resolve the Microsoft CSV's username header. Inspecting the imported property names confirmed the header existed. A literal, quoted property reference inside `ForEach-Object` resolved the issue. I extracted only the usernames for reconciliation, not passwords.

```powershell
$originalUPNs = $provisioningRows | ForEach-Object {
    $_.'User name [userPrincipalName] Required'
}

Compare-Object -ReferenceObject $originalUPNs -DifferenceObject $entraUsers.UserPrincipalName

$hrNames = $hrUsers | ForEach-Object {
    ($_.workEmail -split "@")[0]
}

$provisioningNames = $originalUPNs | ForEach-Object {
    ($_ -split "@")[0]
}

$identityExceptions = Compare-Object -ReferenceObject $hrNames -DifferenceObject $provisioningNames
```

The first comparison returned only the known tenant administrator account on the Entra side. The second returned six expected HR username values and six unexpected provisioning username values. Username correlation is a candidate match, not proof of identity ownership.

I separated these exception populations and examined their HR and Entra attributes. All six missing HR records were active; the six unexpected accounts belonged to Payments Operations and were enabled Member accounts. Additional exact display-name checks found no corresponding matches in the opposite dataset. This supported the proposed remediation in the fictional lab, although display-name checks cannot rule out every alternate identity or name change.

A direct membership query for each of the six unexpected accounts returned zero memberships. This is not proof of zero effective access: application assignments, other access paths and active sessions were not fully assessed.

## Controlled remediation pilot

I generated a structured six-account remediation preview, including the unique Entra object ID, observed enabled state and proposed disabled state. The preview did not change any account.

To limit the impact of the first write operation, I selected one synthetic account by its verified object ID. The procedure separated the read-only investigation from the write operation and used Microsoft Graph's account-state-specific permission rather than requiring broad directory write access.

```powershell
# Excerpts from the single-account pilot, not a bulk remediation script.
Update-MgUser -UserId $pilot.ObjectId -AccountEnabled:$false -ErrorAction Stop

Get-MgUser -UserId $pilot.ObjectId -Property "displayName,accountEnabled" |
    Select-Object DisplayName, AccountEnabled
```

The pilot account was successfully disabled. I independently verified its disabled status in the Entra admin center. The account was retained rather than deleted, allowing the directory identity to be preserved and the change to be reversed if necessary.

The remaining five accounts were not modified. No missing workforce accounts were created, and no departmental group membership changes were made in this session.

## Engineering decisions and trade-offs

| Decision | Rationale and limitation |
| --- | --- |
| Distinguish the administrator account from the HR population | An authorized account outside HR is not automatically an error. This avoided unnecessary remediation of a legitimate directory identity. |
| Reconcile the source file against the directory before troubleshooting the bulk import | Helped locate the discrepancy in the provisioning source, rather than attributing all differences to Entra. |
| Use local-part username matching as an interim correlation method | Allowed investigation despite missing employee IDs in Entra. Username and display-name matching do not replace verified stable identifiers. |
| Disable rather than delete the unexpected pilot account | A reversible containment decision preserves the identity and reduces the impact of an incorrect classification. Disabling an account does not by itself prove existing sessions or all effective access have been removed. |
| Pilot a single change before applying it to five remaining accounts | Limited the scope of the first write and allowed independent verification. Full rollout requires fresh state checks and explicit approval. |

One improvement to the investigation was recognizing the authorized administrator exception earlier. Repeating already-validated counts added little value. Subsequent work should focus on new evidence and changes rather than rechecking the full population without a reason.

## Next steps

- [x] Validate HR record count, employee ID completeness and uniqueness.
- [x] Confirm provisioning-to-directory username alignment and classify the administrator exception.
- [x] Isolate the six missing and six unexpected usernames.
- [x] Evaluate affected HR records, directory account states and direct memberships.
- [x] Generate a six-account remediation preview.
- [x] Disable and independently verify one pilot account.
- [ ] Build and test an idempotent remediation workflow for the remaining five accounts using live account-state verification, per-account exception handling and audit logging.
- [ ] Apply approved remediation to the remaining five accounts and verify outcomes.
- [ ] Provision the six missing active workforce identities after validation.
- [ ] Establish verified identity mappings and populate appropriate employee IDs.
- [ ] Generate a departmental membership preview and pilot approved assignments.

The proposed idempotent workflow was discussed, but implementation and testing were deferred (Step 15). No audit CSV from that workflow was generated or verified, and no repeat-run idempotency test was completed. The previous pilot is the only confirmed account-state write in this session.

## Scope and evidence

This is an independent training lab using synthetic employee data, not a production deployment or regulatory compliance assessment. The results are based on the observed terminal output and the operator's independent Entra admin center verification. Code excerpts require the validated lab variables and appropriate Graph permissions; they are not a standalone production script.

No actual tenant identifiers, personal sign-in names, passwords, tokens or raw directory exports are included in this public report. Future audit artifacts should be sanitized before publication.

## References

- [Day 1: Foundation and reconciliation](day-01-foundation-and-reconciliation.md)
- [ADR-001: Validate before provisioning](../decisions/ADR-001-validate-before-provisioning.md)
- [ADR-002: Preview before apply](../decisions/ADR-002-preview-before-apply.md)
- [Microsoft Learn: Get-MgUserMemberOf](https://learn.microsoft.com/en-us/powershell/module/microsoft.graph.users/get-mgusermemberof)
- [Microsoft Learn: Update-MgUser](https://learn.microsoft.com/en-us/powershell/module/microsoft.graph.users/update-mguser)
