# CRM & SEO Platform — PRD Controlled Amendment Set

**Amendment Version:** 1.0.1
**Base Document:** `docs/CRM-SEO-Platform-PRD-v1.0.1.md`
**Status:** Incorporated into PRD v1.0.1
**Date:** December 6, 2026

## Purpose and source preservation

This amendment set records the approved alignment changes incorporated into PRD v1.0.1. It serves as a change-history and traceability record and is not a replacement for the PRD. The original `all-part.md` source remains unchanged. Preserve existing requirement identifiers unless a new identifier is explicitly specified in this amendment set. The incorporated PRD v1.0.1 is the authoritative requirements baseline.

## A. Deal Handover — Business Rules

In Section 7.7, retain `BR-HANDOVER-001` through `BR-HANDOVER-010` and append:

| ID | Business Rule |
|---|---|
| BR-HANDOVER-011 | The User who initiates a Deal Handover must not approve that same Handover. Approval must be performed by a different authorized Operations User, enforcing separation of duties. |

Replace the paragraph after the Business Rules table that currently leaves the mandatory operational acceptance role open with:

> The Handover must receive explicit approval from an authorized Operations User before it is considered operationally accepted. The Handover initiator must not approve the same Handover. The workflow must support review, requests for clarification or additional information, rejection, correction and resubmission, and final approval. Required fields, exact status labels, and implementation mechanics may be refined during detailed design; the approval authority and separation-of-duties rules are approved MVP requirements.

## B. Deal Handover — Journey 4

Update Journey 4 (Won Deal Handover) in Section 6 so its main flow explicitly contains all of these transitions in order:

1. Submit the Handover for an eligible Won Deal.
2. Review by an authorized Operations User.
3. Reject or request clarification/additional information when required.
4. Correct and resubmit the Handover.
5. Approve by an authorized Operations User other than the initiator.
6. Mark the Deal as operationally handed over only after approval.

The journey must make clear that rejection/clarification does not complete the handover and that the initiator cannot approve their own submission.

## C. Deal Handover — Acceptance Criteria

Retain `AC-HANDOVER-001` through `AC-HANDOVER-008`. Replace the generic criterion `AC-HANDOVER-006` with the following explicit criterion and add two criteria:

| ID | Acceptance Criterion |
|---|---|
| AC-HANDOVER-006 | An authorized Operations User can reject a Handover or request clarification/additional information, and the Handover remains incomplete until it is corrected and resubmitted. |
| AC-HANDOVER-009 | An authorized User can correct and resubmit a rejected or clarification-requested Handover, and the resubmission is available for a new Operations review. |
| AC-HANDOVER-010 | The system prevents the Handover initiator from approving the same Handover, including through direct API requests. |

Update the related acceptance/test coverage so the complete Submit, Review, Reject, Resubmit, Approve path is exercised, including a negative test for self-approval and authorization checks for approval.

## D. Manual Subscription Activation — Priority

In Section 5, change `FR-SUB-008` priority from `Should` to `Must`. Keep its requirement meaning, including authorized Platform Administrator activation/updates during Pilot and auditability. Align any explanatory priority text so manual Pilot activation is a required MVP capability, while automated payment processing remains excluded from MVP.

## E. CSV Export — Priority and Acceptance

In Section 11.8, change `RR-EXPORT-001` priority from `Should` to `Must` and make the requirement explicit:

> The platform must support exporting the main supported MVP reports in CSV format.

In Section 12, replace conditional wording in `AC-REPORT-009` (currently qualified by “where implemented”) with a firm acceptance criterion requiring CSV export for the main supported MVP reports. Export must remain subject to the existing permission, resource-access, and Organization-isolation requirements. PDF, branded templates, scheduled delivery, and advanced report customization remain out of MVP scope.

## F. Internal Product Analytics — Pilot Metrics

In Section 11.9, change priorities as follows:

- `RR-ANALYTICS-003` — Weekly Active Organizations: `Must`.
- `RR-ANALYTICS-004` — Feature Adoption (including CRM and SEO capability adoption): `Must`.

Clarify that the Pilot must collect sufficient product-usage data to measure Organization Activation, Time to First Value, Weekly Active Organizations, and Feature Adoption. The analytics tool/provider remains an implementation decision. Privacy and tenant-isolation requirements remain mandatory. Do not interpret this change as requiring advanced analytics dashboards or collection of unnecessary customer business data.

## G. Accessibility — WCAG 2.2 Baseline

In Section 8, revise the relevant accessibility requirements to explicitly name **WCAG 2.2**. The basic accessibility baseline must be a `Must` requirement for MVP development and cover at least semantic structure, keyboard operation of core workflows, visible focus, sufficient contrast, accessible control names/labels, and understandable validation/error feedback. Full WCAG 2.2 conformance is not claimed as an MVP release criterion and remains a later improvement. Align `NFR-UX-010` and `NFR-UX-012` wording and priority so normative wording (`must`/`should`) matches the priority column.

## H. Risk Ownership and Assumption Statuses

In Section 14:

- Require every High and Critical risk to have a named owner when the risk register is established for implementation/Pilot governance; remove conditional wording such as “when team structure permits.”
- Use exactly these assumption-validation statuses: `Validated`, `Rejected`, and `Unvalidated`.
- Replace inconsistent alternatives such as “partially validated” or “unresolved” when they are being used as assumption-validation statuses. An open question may remain `Open`; do not conflate question status with assumption-validation status.

## I. Contact and Organization Relationship

Retain `BR-CRM-001` through `BR-CRM-008`. Confirm the rules state all of the following consistently:

- A Contact belongs to exactly one Organization.
- A Contact may be associated with at most one Company at a time in the MVP.
- If associated, the Company and Contact must belong to the same Organization.
- A Contact may exist without a Company association where supported by the CRM workflow; this does not create a separate tenant.

Align the Company/Contact journey and acceptance criteria with these rules.

## J. GSC Mapping and Historical Data

Confirm the PRD states that each Website may have only one active GSC Property mapping at a time in the MVP. Changing/replacing a mapping must not silently delete previously synchronized historical data. Preserve provenance so historical data can be interpreted against its source Property and applicable mapping period.

## K. Priority-language consistency review

As part of incorporation, reconcile requirement wording and priority for at least the following known cases:

- `NFR-SEC-009`: normative “should” wording with `Must` priority.
- `NFR-PERF-001` and `NFR-PERF-003`: normative “should” wording with `Must` priority.
- `NFR-UX-012`: normative “must” wording with `Should` priority.

Do not change the intended scope silently. Either align the normative wording to the approved priority or change the priority only when supported by an approved product decision.

## L. Document metadata and governance

Update the PRD metadata to:

- **Document Status:** Approved Baseline
- **Version:** 1.0.1 (or the repository's agreed patch-version convention)
- **Date:** December 6, 2026

Correct the known typo `viموافقهمsible` to `visible`. Keep the original `all-part.md` unchanged as the historical source. Record this amendment in `docs/DECISION-LOG.md` after the decision log is created.

## M. Validation checklist after incorporation

- [ ] All requirement/business-rule/acceptance-criterion identifiers remain unique.
- [ ] New identifiers `BR-HANDOVER-011`, `AC-HANDOVER-009`, and `AC-HANDOVER-010` are unique in the PRD and do not conflict with pre-existing identifiers.
- [ ] Every Must requirement has compatible acceptance criteria and test coverage.
- [ ] Handover Submit, Review, Reject, Resubmit, Approve is represented consistently in Journey, Business Rules, Acceptance Criteria, and tests.
- [ ] Self-approval is blocked in both application and API-level authorization tests.
- [ ] Contact and Company associations are Organization-scoped.
- [ ] One active GSC Property mapping per Website is enforced and historical data is preserved.
- [ ] CSV export and Pilot analytics priorities match approved MVP decisions.
- [ ] WCAG 2.2 baseline wording and priorities are consistent.
- [ ] High/Critical risk ownership and assumption status vocabulary are consistent.
- [ ] PRD and Architecture v1.1 have no unresolved normative conflicts.

## N. GSC Historical Data Provenance

Add acceptance criterion `AC-GSC-012` to ensure that historical
GSC records retain their source Property and applicable
Website-to-Property mapping period.

This supports reliable historical reporting when a Website's
active GSC Property mapping changes.