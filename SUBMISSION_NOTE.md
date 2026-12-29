# Submission note

## What I pulled, and what I left out

The connector reads Sage Accounting API v3.1 resources: ledger accounts, contacts, sales invoices, purchase invoices, bank accounts, other payments and financial settings. These are normalized into Buki's canonical LedgerAccount, Party, Invoice and BankTransaction types. Account groups map to canonical account types; customer and supplier contacts map to parties; invoice lines retain their net amounts and ledger references; other payments become signed bank transactions. IDs use the `sage:` prefix.

I excluded full bank statement transaction history, journals, products, tax-rate resources and other resources not required by the current Finance module. The connector currently uses Other Payments for direct payment transactions. It does not claim to provide complete bank statement history or GST reporting.

## How it stays in sync

The first sync retrieves the available records, normalizes them and stores them in `.data/store.json`. Later syncs retrieve the records again and compare them by ID. New, changed and missing records are counted as added, changed and removed. I verified payment creation (`added: 1`), modification (`changed: 1`) and deletion (`removed: 1`) using my Sage trial business.

The cron command runs immediately and then every 300 seconds by default. The interval is configurable, with a minimum of five seconds. It prevents overlapping sync runs.

I verified scheduled synchronization using `npm run cron` with a temporary 10-second interval. After editing a payment in Sage Accounting, the next scheduled sync automatically detected the update and reported `changed: 1`, without manually running the sync command.

## When Sage is slow, down, or returns something unexpected

The client uses a 10-second request timeout and reports network, authentication, HTTP and response-shape errors. OAuth access tokens are refreshed before expiry, with a 60-second buffer. If a finance pull fails, the previous finance records remain in the store and the sync run records the failure instead of replacing the data with empty records. Invalid or incomplete normalized records are skipped. Missing values are not deliberately replaced with zero.

## What I would still worry about

Before production use, I would add broader Sage-specific automated tests, investigate rate-limit handling and pagination-loop protection, improve validation of unknown invoice statuses and monetary values, and test concurrent token refresh across multiple application instances. Token-file permissions and encryption also need attention. Other Payments are not a replacement for full bank transaction history. The connector currently targets UK Sage Accounting API v3.1 and does not implement Indian GST.

## Questions I asked

I did not post any questions in Buki Discussions during this implementation. I referred to the project documentation, repository code and Sage Accounting API documentation to understand the requirements and make implementation decisions.