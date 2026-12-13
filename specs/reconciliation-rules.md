# Daily Ledger Reconciliation Rules

## Settlement Matching Tolerance 
1. Exact match required on `invoice_id` and `currency_code`
2. Foreign exchange rounding variance up to `0.01` minor units is auto-approved.
3. Variance exceeding `0.01` flag the entry as `DISPUTED_AUDIT` for manual review

## End-of-Day Cutoffs
- Batch reconciliation runs daily at `23:30 UTC` before ledger snapshot archiving
