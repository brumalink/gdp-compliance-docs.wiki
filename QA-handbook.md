# QA handbook

## Who we are

| Role | Person |
|---|---|
| Head of Quality, Responsible Person (GDP) | Joanna Kowalczyk |
| QA & Compliance | Piotr Kaczmarek |

## Duty officer

One QA person is on duty 24/7 for excursion assessments (SOP-TR-07: decision within 4 hours).
Rotation: weekly, handover Monday 08:00.

## Where things are

- SOPs, registers, validation records: this repository
- Stability data per product: QA shared drive (restricted)
- Excursion rules as implemented in the platform: `shipment-platform/docs/excursion-rules.md`
- Monthly KPI reports: `cold-chain-reports`

## Records we must be able to produce for 5 years

- Every version of every SOP, with who approved it and when → repository history + pull request reviews
- Deviations and their discussion → deviation register + issues in this repository
- Validation records and restore tests → `validation/`

All of these live in repositories. They are backed up daily to independent, immutable storage, and we witness a
restore test every quarter (see the Q2 2026 record in `validation/restore-tests/`).
