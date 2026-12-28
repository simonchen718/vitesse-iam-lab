# ADR-001 — Require verified identity correlation before granting access

**Date:** December 28, 2026  
**Status:** Accepted for the lab; implementation of remediation and membership is pending.

## Context

The HR dataset is authoritative for employee records. The Entra directory contains 1,001 accounts, while HR and the original provisioning source each contain 1,000 records. The source comparison revealed six expected active employee usernames that were missing and six unexpected employee-like usernames. All directory employee IDs were blank.

A department attribute alone is insufficient to establish a user's employment, identity ownership or authorization.

## Options considered

1. Assign membership to every enabled account based on the department attribute.
2. Immediately replace or delete the unexpected accounts.
3. Reconcile the datasets and require verified identity correlation and eligibility before a group membership write.

## Decision

Use option 3. Existing department groups remain empty of new bulk assignments until the relevant identities and access approvals are validated. Maintain an exception report, investigate account ownership and the originating source-data mismatch, and use stable employee identifiers mapped to Entra object IDs after approved remediation. Apply approved changes with a pilot and verify the results.

## Consequences and trade-offs

- Reduces the risk of assigning access to an unverified identity or losing legitimate access.
- Provides a defensible audit trail and separates correction of identity data from authorization.
- Adds investigation time and delays automated membership.
- Requires follow-up controls for stable identifiers, source versioning, approvals, recoverability and audit evidence.

The source-data discrepancy has been isolated upstream of import, but its precise origin and exception ownership are unresolved. No remediation or membership assignment is claimed as completed.

## Related evidence

[Day 1 lab report](../labs/day-01-foundation-and-reconciliation.md)
