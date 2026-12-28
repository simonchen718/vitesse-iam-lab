# ADR-002 — Separate preview, apply and verification in group automation

**Date:** December 28, 2026  
**Status:** Accepted and demonstrated for initial departmental group creation.

## Context

Vitesse requires eleven ordinary departmental security groups with standardized names. Creating objects individually through the portal is practical for a pilot but repetitive and error-prone at scale.

## Options considered

- Manual creation of every group.
- One bulk write without an existence check.
- PowerShell and Microsoft Graph automation with a name-based existence check, explicit preview/apply mode and post-change validation.

## Decision

Use the third approach. First create a single security group to validate the cmdlet and properties. Then iterate through the approved department mapping, query each expected name, skip existing groups, flag ambiguous matches, and create only missing groups after reviewing the preview. Verify the total and configuration in Entra.

## Consequences and trade-offs

- Consistent naming, repeatable execution and reduced risk of accidental duplicate creation.
- A configuration flag controls writes; changing that flag does not itself execute the loop.
- A name-only existence check is a basic idempotency measure, not a complete production control. Concurrent operations, ambiguous names, differing group configuration and transient API errors require additional handling.
- Assigned security groups support deliberately reviewed membership decisions, but require ongoing maintenance. Dynamic membership may be appropriate with validated attributes and suitable licensing.
- Production automation should incorporate more restrictive approved authorization, stable identifiers, structured logging, retries, testing and change control.

All eleven groups were created and verified after the preview and apply runs. Membership provisioning was deferred until identity correlation and eligibility can be validated.

## Related evidence

[Day 1 lab report](../labs/day-01-foundation-and-reconciliation.md)
