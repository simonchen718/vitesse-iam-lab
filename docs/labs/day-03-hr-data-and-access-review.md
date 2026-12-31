# Day 3 — HR data validation and departmental access review

**Date:** December 30, 2026  
**Scope:** Read-only analysis of synthetic HR records  
**Status:** Departmental queries completed; identity and access validation pending

## Objective

Before assigning departmental access in Entra ID, I wanted to understand which Vitesse employees are eligible for that access. I used the HR dataset to investigate employee status, department membership and record counts. This exercise establishes the HR side of an access review; it does not yet verify actual directory permissions.

## Source data validation

I started a new PowerShell session and checked that the local HR file was available.

```powershell
Test-Path "$HOME/Downloads/vitesse_hr_users.csv"
```

The result was `True`. However, checking `$hrUsers.Count` returned `0` because the variable had not been populated in the new session. The source file still existed on disk.

My first import command also displayed the entire dataset in the terminal because I had omitted the variable assignment. I corrected the approach by assigning the output to a variable.

```powershell
$hrUsers = Import-Csv -Path "$HOME/Downloads/vitesse_hr_users.csv"
$hrUsers.Count
```

The expected count is 1,000, based on the original HR dataset. The post-import total was not separately reported during this session.

This reinforced the difference between verifying a file, loading data into memory and displaying records. In a recurring IAM process, these should be separate steps, with validation performed before the data is used to make access decisions.

## Departmental queries

### Engineering headcount

```powershell
($hrUsers | Where-Object department -eq "Engineering").Count
```

**Observed result:** 210 records.

I used the simplified property-comparison syntax for a single condition. The parentheses evaluate the filter before `.Count` returns the number of matching records.

### Terminated employee screening

```powershell
($hrUsers | Where-Object employmentStatus -eq "Terminated").Count
```

The query was constructed and reviewed. The expected result is 30 from the earlier HR baseline; a new execution count was not reported on Day 3.

For a follow-up investigation, the same filter can be combined with attribute selection rather than returning all available HR fields:

```powershell
$hrUsers | Where-Object employmentStatus -eq "Terminated" |
    Select-Object employeeId, displayName, department, employmentStatus
```

This identifies HR records for review, not accounts that have been confirmed to retain access.

### Finance department inventory

```powershell
$hrUsers | Where-Object department -eq "Finance" |
    Select-Object employeeId, displayName, employmentStatus
```

I independently constructed this query after practicing how to combine filters and attribute selection. The expected total is 55 Finance records from the existing HR baseline.

### Active Finance employees

I used a script block to combine the department and employment status conditions.

```powershell
($hrUsers | Where-Object {
    $_.department -eq "Finance" -and
    $_.employmentStatus -eq "Active"
}).Count
```

**Observed result:** 53 active Finance employee records.

With a baseline of 55 Finance records, this suggests two employees whose HR status is not Active. Their records and specific statuses still need to be confirmed. The count does not establish whether either identity has an enabled Entra account or any inappropriate entitlements.

## Results

| Check | Result | Evidence status |
| --- | ---: | --- |
| HR source file exists | True | Observed |
| HR record count before import | 0 | Observed; variable unpopulated |
| Total HR records | 1,000 | Prior baseline |
| Engineering records | 210 | Observed |
| Terminated records | 30 | Prior baseline; new execution pending |
| Finance records | 55 | Prior baseline |
| Active Finance records | 53 | Observed |
| Non-active Finance records | 2 | Calculated from baseline; verification pending |

## Engineering decisions

- **Validate inputs before processing.** A file existing on disk does not establish that its records have been loaded, or that its contents are complete and current. Further checks should cover the expected schema, unique identifiers and source freshness.
- **Keep the query aligned with the requirement.** Use `Where-Object` to filter records, `Select-Object` to limit the returned attributes, and `.Count` when only a total is needed. Avoid selecting unnecessary properties for a count.
- **Use simple syntax when one condition is sufficient.** A script block is useful when several conditions must be evaluated together. The trade-off is that more expressive logic requires careful attention to variable references, operators and braces.
- **Separate HR eligibility from directory authorization.** Employment status provides a starting point for investigation, not sufficient evidence to grant or revoke access. Verify identity correlation, account state, actual entitlements and the applicable policy before making changes.

## Open investigation

The next step is to identify the two apparent non-active Finance records using a department filter and the `-ne` comparison operator. Then:

1. Verify the total Finance count and the specific employment statuses of the exceptions.
2. Correlate each record with the correct Entra identity using a verified identifier or approved mapping.
3. Inspect account state and group membership with read-only Microsoft Graph queries.
4. Determine whether any remediation is required under the lab's access policy, and document approval and validation before applying it.

The Day 1 reconciliation discrepancies remain open. No new account or group membership changes were confirmed in this session.

## Related documentation

- [Day 2 — PowerShell for IAM investigations](day-02-powershell-iam-investigation.md)
- [Day 1 — Foundation, group automation and reconciliation](day-01-foundation-and-reconciliation.md)
- [ADR-001 — Validate identity correlation before granting access](../decisions/ADR-001-validate-before-provisioning.md)
- [ADR-002 — Separate preview, apply and verification](../decisions/ADR-002-preview-before-apply.md)
