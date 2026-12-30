# Day 2 — PowerShell for IAM investigations

**Date:** December 29, 2026  
**Project:** Vitesse IAM Lab (fictitious fintech)  
**Status:** Partial session completed; read-only investigation; reconciliation remains open.

## Objective

Develop practical PowerShell skills through identity and access management (IAM) incidents rather than studying syntax in isolation. The initial task was to inspect local, synthetic HR identity data and construct a query for Engineering employees.

## What I practiced

- Distinguished approved PowerShell verbs from executable commands and learned the Verb-Noun naming convention.
- Used the command discovery and help workflow to understand available commands, parameters and syntax.
- Distinguished command types (such as Alias and Function) from command names.
- Constructed a department filter using a variable, the pipeline, object properties and comparison operators.
- Investigated why filtering returned full employee records rather than a count or a small set of attributes.

## Investigation — Engineering department audit

**Business requirement:** Identify Engineering employees in the HR dataset and verify the number of matching records before proceeding to access analysis.

**Scope:** Local synthetic HR data. No directory changes were required.

### Discover commands and syntax

```powershell
Get-Verb
Get-Command -Noun MgUser
Get-Command Get-MgUser -Syntax
Get-Help Import-Csv -Examples
```

`Get-Verb` describes approved naming verbs. `Get-Command` discovers actual commands; the `-Syntax` option inspects their accepted parameter combinations without executing the named command. Microsoft Graph commands are available through the installed modules.

### Filter the employee records

```powershell
$hrUsers = Import-Csv -Path "$HOME/Downloads/vitesse_hr_users.csv"

$hrUsers | Where-Object {
    $_.department -eq "Engineering"
}
```

The variable stores imported objects, the pipeline passes them to the filter, and the script block evaluates each record's department. The query returned employee records, but the count and completeness were not verified before the session ended.

### Troubleshooting and proposed validation

The initial output was longer than intended because `Where-Object` filters records rather than selecting particular properties or calculating a count. No directory remediation was needed. The following follow-up checks were discussed but remain to be verified:

```powershell
# Recreate the filtered collection in memory.
$engineeringUsers = @($hrUsers | Where-Object {
    $_.department -eq "Engineering"
})

# Check only the number of matching records.
$engineeringUsers.Count

# Display only the attributes needed for the investigation.
$engineeringUsers | Select-Object displayName, employeeId
```

An alternative for a one-off count is `$engineeringUsers | Measure-Object`.

| Check | Expected | Observed status |
| --- | ---: | --- |
| HR dataset count | 1,000 | Confirmed on Day 1; rerun pending |
| Engineering employee records | 210 | Day 1 baseline; Day 2 filter attempted, count pending |
| Active Engineering employee records | To be determined | Pending |
| Directory mutations | None for this exercise | None confirmed |

The numbers above are baseline expectations, not new Day 2 test results.

## Engineering decisions and trade-offs

| Decision | Rationale | Trade-off |
| --- | --- | --- |
| Learn through IAM incidents | Connect commands to practical identity security and business requirements. | Some language features will be learned later as needed. |
| Investigate before changing access | Establish the facts and preserve least privilege before any mutation. | Read-only queries identify problems but do not remediate them. |
| Select only necessary attributes | Reduce output noise and unnecessary disclosure. | Additional fields may be needed for deeper investigation. |
| Store filtered results when further checks are needed | Reuse the same collection for reporting and validation. | A simple count pipeline is sufficient for one-off checks. |

## Existing reconciliation — unchanged

The Day 1 baseline consists of 1,000 HR records, 1,001 Entra accounts and 11 security groups. The HR-to-provisioning comparison identified six expected identity values absent from the provisioning source and six unexpected values. The provisioning-to-directory comparison identified one extra account relative to the original provisioning list. These exceptions are open; account counts alone do not establish correct identity mapping or authorization.

No new membership assignment, reconciliation remediation or privileged changes were confirmed on Day 2.

## Next steps

- [ ] Reimport the local HR CSV in a fresh PowerShell session and verify the record count.
- [ ] Validate the Engineering count against the expected baseline.
- [ ] Add a second condition for Active employment status, count the results and record the actual outcome.
- [ ] Verify identity mappings and resume the read-only reconciliation investigation before applying group membership.
- [ ] Document actual test results and reviewed automation scripts in subsequent commits.

## References

- [PowerShell command discovery](https://learn.microsoft.com/powershell/scripting/discover-powershell)
- [PowerShell help system](https://learn.microsoft.com/powershell/scripting/learn/ps101/02-help-system)
- [PowerShell objects and properties](https://learn.microsoft.com/powershell/scripting/learn/ps101/03-discovering-objects)
- [Microsoft Graph Users module](https://learn.microsoft.com/powershell/module/microsoft.graph.users/)

[Previous journal: Day 1 — Foundation and reconciliation](day-01-foundation-and-reconciliation.md)
