# Billing Invoice Ledger Specification

## Core Ledger Fields
- `invoice_id` - Unique UUIDv4 identifier per billing cycle
-  currency_code`- Three-letter ISO 4217 currency code (`USD`, `EUR`, `NGN`, `GBP`)
- `settlement_status`- Lifecycle statuses: `DRAFT`, `ISSUED`, `SETTLED`, `VOID`.
