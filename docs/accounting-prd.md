# Accounting System PRD

## 1. Product overview

The accounting system is the financial record of truth for a car rental operation. It must capture each monetary event, produce accurate customer-facing invoices and credit notes, reconcile payment activity with bank records, calculate taxes, support period-end accounting, and preserve an audit trail.

This PRD is based on the accounting discovery questions in issue [#1](https://github.com/kanhaiyakumarsharmaproton/ai-sdlc/issues/1). Items marked as decisions or assumptions below are proposed defaults; business policy owners must confirm them before implementation.

## 2. Goals

- Record all revenue, receivable, tax, refund, payment, fee, deposit, and adjustment events without manual re-entry.
- Produce invoices and credit notes that are accurate, traceable, legally compliant, and correctable.
- Reconcile gateway and bank activity with rental and accounting records.
- Support daily operations and period-end close with configurable accounting periods and chart-of-account mappings.
- Provide role-based financial reporting and a complete immutable audit trail.
- Integrate with external payment gateways and accounting/ERP platforms through idempotent APIs.

## 3. Non-goals

- Replacing the core payment gateway or bank.
- Supporting tax filing or statutory tax submission as a first release.
- Replacing payroll or general-ledger forecasting systems.
- Providing tax advice or jurisdiction-specific legal determinations.
- Performing automatic currency conversion where exchange rates are not supplied or approved.

## 4. Primary users

| Persona | Responsibilities |
|---|---|
| Rental agent | Reviews charges, issues invoices, applies approved adjustments, and processes refunds. |
| Finance operator | Posts journals, reconciles transactions, resolves discrepancies, and closes periods. |
| Finance approver | Reviews and approves adjustments, reversals, credit notes, and period closures. |
| Tax/accounting administrator | Maintains tax rules, chart of accounts, accounting calendars, and integrations. |
| Auditor/read-only analyst | Reviews financial reports and immutable audit history. |
| System administrator | Manages service credentials, permissions, and system configuration. |

## 5. Functional requirements

### 5.1 Financial event capture

The system must support these source events:

- Reservation hold or authorization.
- Authorization success, failure, cancellation, and expiry.
- Payment capture and split-tender capture.
- Deposit and prepayment receipt.
- Pickup, return, extension, overtime, and partial-day charges.
- Base rental and mileage charges.
- Optional extras, insurance, fuel, toll, late-return, cleaning, damage, and delivery fees.
- Cancellation, refund, chargeback, and wallet credit.
- Manual adjustment, reversal, void, and credit note.

For every event, the system must retain:

- Unique source and accounting identifiers.
- Rental, invoice, customer, location, vehicle, and currency identifiers where applicable.
- Gross, tax, discount, and net amounts.
- Accounting period and transaction timestamps in UTC plus the source timezone.
- User or service principal that created or approved the event.
- Idempotency key and source-system reference.

### 5.2 Deposits and prepayments

- Deposits and prepayments must be recorded as customer obligations/liabilities, not revenue, until earned.
- The system must distinguish an authorization hold from a captured payment.
- An authorization hold must not create revenue or an invoice by itself.
- Releasing, capturing, or refunding a deposit must create a complete, linked accounting trail.
- Unsettled prepayments must appear in receivable or liability reports by maturity and currency.

### 5.3 Invoicing

- The system must generate invoices for the full rental lifecycle and maintain immutable finalized snapshots.
- The invoice must show an itemized subtotal, discounts, each applicable tax, fee, total, paid amount, and balance due.
- Tax-inclusive and tax-exclusive display modes must be configurable by jurisdiction and rendered consistently on booking views and final invoices.
- Customers with valid tax exemptions must be supported only after a validated certificate or tax ID is attached.
- Invoice identifiers must be unique, sequential according to applicable legal rules, and never reused.
- Corrections must use a credit note or approved reversing entry; finalized invoices must not be silently overwritten.
- Partial refunds, split-tender refunds, and post-invoice adjustments must be linked to the original invoice and preserve the original snapshot.
- Invoice generation may occur at pickup or final return; the default proposed policy is finalization on return after all adjustments, with confirmation invoices treated as estimates.

### 5.4 Pricing and tax calculation

- The pricing engine must calculate prorated rental periods, overtime, extensions, and partial days using the location's configured calendar and rounding rules.
- Tax rules must be effective-dated and resolved by the transaction location, tax jurisdiction, customer category, product category, and tax-effective timestamp.
- Multiple tax components, including compound taxes where required, must be supported.
- Tax configuration changes must not retroactively alter finalized transactions.
- Currency precision and rounding must follow ISO 4217 or approved provider rules and must be configurable without floating-point arithmetic.

### 5.5 Journals and chart of accounts

- The system must maintain an effective-dated chart-of-account mapping for rental products, taxes, fees, discounts, receivables, payment methods, refunds, chargebacks, deposits, and revenue.
- Each financial event must produce balanced journal lines where a journal posting is applicable.
- Manual journal creation must require maker-checker approval according to configured segregation-of-duties policy.
- Posting must be atomic, idempotent, and reversible through linked entries rather than direct record mutation.
- Unsupported or unmapped account combinations must fail posting and enter an exception queue.

### 5.6 Reconciliation

- The system must import or receive gateway and bank records and match them to captured payments, refunds, chargebacks, fees, and disbursements.
- Matching must support exact matching and configurable tolerance rules for amount, currency, date, location, and reference fields.
- Reconciliation must identify matched, unmatched, duplicate, and partially matched items.
- Operators must be able to assign discrepancies, add resolution notes, link evidence, and escalate unresolved items.
- Reconciliation must run at configurable intervals; the proposed default is daily for gateway data and on an agreed bank cadence.
- A discrepancy must remain visible until explicitly resolved and approved by an authorized role.

### 5.7 Refunds and adjustments

- The system must support full and partial refunds, split-tender refunds, wallet credit, and post-invoice adjustments.
- Refunds must require approval above a configurable threshold.
- Refund execution must validate that remaining refundable balance is sufficient.
- Gateway refund success, failure, and delayed settlement must be represented independently from the accounting refund journal.
- Reversals and credit notes must retain the original transaction, reason, approver, and supporting evidence.

### 5.8 Period close and ERP integration

- The system must support daily, monthly, fiscal-year, and custom accounting-period calendars.
- Period close must prevent new postings to closed periods and require reversal or reopening approval.
- Posting must support asynchronous delivery to an ERP and retry without duplicate entries.
- ERP failures must not be silently discarded; failures must remain visible with payload, error, retry count, and timestamps.
- The integration contract must support full or incremental export and include an export audit record.

### 5.9 Reporting

The system must provide:

- Daily transaction summary.
- Cash and settlement reconciliation report.
- Revenue by location, vehicle, customer, channel, payment type, tax type, and rental status.
- Accounts receivable aging.
- Payables and bank/ERP settlement reports.
- Refund, chargeback, adjustment, and credit-note reports.
- Tax liability report by jurisdiction and filing period.
- Deposit and prepayment liability report.
- Period-end and trial balance exports.

Reports must support date, location, currency, tax jurisdiction, status, vehicle, channel, and customer filters. Export formats must include CSV and PDF; XLSX is required when enabled for finance users.

## 6. Audit and security requirements

- The audit trail must record creation, modification, void, posting, reversal, approval, rejection, and export actions.
- Audit records must include actor, timestamp, before/after values, source event, reason, IP or service identity, and correlation ID where available.
- Audit history must be append-only and tamper-evident.
- Sensitive financial data must be access-controlled by role and, where applicable, location or organization.
- Segregation of duties must prevent the same user from creating and approving high-risk journals or refunds above a threshold.
- Users must not be able to delete a posted financial document or replace its original invoice snapshot.
- Sensitive data must be encrypted at rest and in transit.
- Retention periods must follow applicable legal, tax, and privacy requirements; proposed default is 7 years, configurable by jurisdiction.

## 7. Data model

Minimum entities:

- Customer
- Rental
- Vehicle
- Location
- Currency
- Invoice
- Invoice line
- Tax calculation
- Payment
- Authorization hold
- Refund
- Chargeback
- Deposit/prepayment liability
- Journal entry
- Journal line
- Chart of accounts
- Accounting period
- Reconciliation batch
- Reconciliation item
- ERP export
- Adjustment/credit note
- Audit event

Every monetary field must use integer minor units or a decimal type; it must not use binary floating-point arithmetic.

## 8. API and integration behavior

- Provider and ERP calls must use signed, authenticated, rate-limited, and retried requests.
- Incoming events must carry an idempotency key and de-duplicate repeated delivery.
- Writes must return stable transaction identifiers and preserve source-system identifiers.
- Integrations must publish accepted, failed, pending, and retried states.
- Webhook handlers must verify provider signatures and tolerate duplicate/out-of-order delivery.
- Export payload schemas must be versioned and backward compatible.

## 9. Non-functional requirements

- Financial posting API availability target: 99.95% monthly, excluding published maintenance.
- Payment reconciliation should complete a normal daily batch within 2 hours of source availability.
- Financial events must appear in operational reports within 5 minutes after successful posting.
- A period-end close batch must tolerate no more than 15 minutes of operational downtime; exact SLO to be confirmed.
- API p95 latency should be under 500 ms for standard read/write operations at the agreed peak load.
- Concurrent postings must not create duplicate journals or over-refund the source transaction.
- Backups must be tested regularly; recovery point objective is 15 minutes and recovery time objective is 4 hours, subject to business approval.
- Retention, deletion, masking, and export behavior must comply with applicable privacy regulations.

## 10. Acceptance criteria

1. A reservation authorization creates no revenue or finalized invoice.
2. A captured rental payment creates one balanced journal set and one traceable invoice or liability-linked invoice state.
3. An itemized invoice includes subtotal, discounts, taxes, fees, paid amount, and remaining balance.
4. Tax-effective-date changes alter future transactions only, with no change to finalized transactions.
5. A full or partial refund cannot exceed the refundable balance and produces a linked credit/reversal entry.
6. Reconciliation matches gateway and bank events idempotently and exposes every unmatched or duplicate item.
7. An approved reversal creates a linked reversal and does not mutate or delete the original entry.
8. Closing an accounting period blocks ordinary postings to that period; reopening or reversal requires approval.
9. An ERP retry with the same idempotency key cannot create duplicate journal entries.
10. Audit history shows the actor and reason for every posted, modified, voided, reversed, or adjusted transaction.
11. Reports and exports can be filtered by location, date, currency, tax jurisdiction, channel, and status.
12. Unauthorized or segregated-duty-conflicting actions are denied and logged.

## 11. Open discovery decisions

These requirements must be confirmed through stakeholder interviews before detailed solution design:

1. Name and versions of current ERP/accounting and payment systems.
2. Supported fiscal calendars, accounting periods, currencies, locales, and chart-of-account hierarchy.
3. When invoices are legally issued and whether confirmation, pickup, and final documents require separate numbering.
4. Jurisdictions, tax products, tax-inclusive/exclusive display, compound-tax rules, and exemption evidence.
5. Deposit, hold, prepayment, cancellation, and no-show accounting policies.
6. Credit, invoice, refund, void, and reversal approval thresholds.
7. Bank/gateway settlement file formats, reconciliation cadence, and discrepancy tolerance.
8. ERP posting rules, export format, delivery SLA, and period-close sequencing.
9. Required reports, report fields, export formats, and report retention periods.
10. Segmentation of financial permissions by location, company, role, and approval limit.
11. Legal record retention and privacy deletion requirements.
12. Expected transaction volume, peak posting/concurrency, and disaster recovery targets.

## 12. Delivery phases

### Phase 1: Financial foundation

- Event ledger and journal posting.
- Chart of accounts and accounting periods.
- Invoice and credit-note documents.
- Basic refunds and deposit handling.
- Maker-checker controls and audit log.

### Phase 2: Reconciliation and tax

- Effective-dated tax engine.
- Gateway and bank reconciliation.
- Chargeback and split-tender support.
- Tax and discrepancy reports.

### Phase 3: ERP and reporting

- ERP exports and retries.
- Period-close workflow.
- Operational and period-end dashboards.
- Advanced export and role/location controls.

## 13. Release success metrics

- 100% of finalized financial events produce the required accounting record or a visible exception.
- 99% or higher of gateway transactions auto-match on first reconciliation pass.
- Zero duplicate journal entries caused by retries or replayed events.
- 100% of high-risk reversals and adjustments include approver and reason metadata.
- Month-end close manual exceptions decrease by an agreed baseline after ERP integration stabilizes.

## 14. Assumptions

- The rental platform is the operational source of truth for rental, customer, and vehicle events.
- The ERP is the final statutory ledger unless the confirmed architecture names another system.
- Card gateway authorization and capture remain separate financial states.
- Taxes are transactional snapshots; configuration changes do not revise finalized tax amounts.
- Monetary values use the smallest currency unit or decimal precision stored with the transaction.
- The PRD is a functional baseline and does not replace jurisdiction-specific accounting or tax review.
