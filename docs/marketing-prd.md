# Marketing System PRD

## 1. Product overview

The marketing system supports promotion discovery, campaign execution, offer eligibility, customer communication, and marketing performance reporting for a car rental platform. It must connect campaign and offer rules to the quote and reservation flow while preserving traceability, approval controls, privacy preferences, and reliable customer experience during demand peaks.

This PRD is based on the marketing discovery questions in issue [#2](https://github.com/kanhaiyakumarsharmaproton/ai-sdlc/issues/2). Items marked as decisions or assumptions below are proposed defaults; business policy owners must confirm them before implementation.

## 2. Goals

- Let authorized marketing users create, approve, publish, pause, and retire offers and campaigns.
- Calculate eligible promotions consistently across website, mobile, call center, and partner booking channels.
- Provide effective-dated, location-specific, customer-specific, and channel-specific pricing and offers.
- Support consent-aware email, SMS, push, and in-app customer communication.
- Give marketing operations real-time and scheduled campaign, revenue, conversion, and redemption reporting.
- Preserve an immutable audit trail for campaign, pricing, discount, and communication changes.

## 3. Non-goals

- Building a replacement customer data platform or generalized CRM.
- Replacing the payment, vehicle inventory, tax, or accounting systems.
- Providing automated regulatory or legal determinations for privacy and consent.
- Providing a media-buying or external advertising-network management platform.
- Replacing customer support, call routing, or partner marketplace operations.

## 4. Primary users

| Persona | Responsibilities |
|---|---|
| Marketing administrator | Creates campaigns and promotions, manages segments, and schedules communications. |
| Marketing approver | Reviews campaign terms, pricing changes, audience, and publishing impact. |
| Pricing manager | Maintains effective-dated rates and approves special or location-specific prices. |
| Customer communications operator | Reviews audiences and sends or schedules approved customer messages. |
| Rental agent | Applies customer-eligible offers and explains traceable pricing decisions. |
| Marketing analyst | Reviews campaign performance, exports reports, and evaluates conversion and revenue. |
| Compliance or privacy officer | Reviews consent rules, retention policies, opt-outs, and marketing audiences. |
| System administrator | Manages integrations, identities, permissions, and system configuration. |

## 5. Functional requirements

### 5.1 Campaign and promotion management

- The system must support campaigns for percentage discounts, fixed discounts, free add-ons, packages, upgrade offers, flash sales, early-bird rates, long-term rentals, loyalty offers, referrals, and corporate agreements.
- Campaigns and offers must have a status, owner, effective dates, expiration, timezone, target channels, and optional location, vehicle, duration, and customer constraints.
- Marketing administrators must not publish an offer until required approval rules are satisfied.
- Authorized users must be able to create, validate, preview, approve, publish, pause, resume, and retire campaigns.
- Retiring or pausing a campaign must stop new eligibility while preserving existing reservation snapshots and an audit record.
- Offer changes must support an effective time and must not retroactively change completed or confirmed reservations unless an explicit adjustment workflow is used.
- Scheduled publishing and retirement must be processed independently of the booking API.
- Campaign names and public descriptions must be controlled separately from internal notes and operational configuration.

### 5.2 Eligibility and offer resolution

- The offer engine must evaluate booking context, including dates, locations, vehicle type, rental duration, customer segment, channel, coupon code, inventory, and customer eligibility.
- Eligibility rules must support inclusive and exclusive date ranges, minimum and maximum rental duration, minimum booking value, mileage rules, and required or excluded add-ons.
- A promotion must expose an eligibility result and machine-readable reason when it cannot be applied.
- The system must support combinable and non-combinable promotions.
- Combinations must have a deterministic resolution policy and conflict priority configured per offer or campaign.
- The default proposed policy is to apply at most one automatic campaign discount and allow one valid customer coupon unless policy explicitly permits more.
- The system must enforce usage limits per customer, booking, campaign, and coupon.
- Redemption budgets must prevent overspending and must expose remaining budget to authorized operators.
- Promotion calculations must occur using integer minor units or decimal arithmetic and must not use binary floating-point arithmetic.
- The system must apply discounts according to a configurable jurisdiction and accounting policy; the default proposed behavior applies discounts to the base rental and eligible add-ons before taxes unless the offer states otherwise.
- The engine must use an immutable offer snapshot when a valid quote is created and retain that snapshot in the booking record.
- Expired, paused, or inventory-unavailable offers must not be silently substituted; the quote must explain that the offer is unavailable and preserve the customer's other selections.

### 5.3 Pricing and inventory offers

- Customer-visible prices must support effective-dated vehicle, location, duration, season, demand, day-of-week, mileage, insurance, channel, and customer-segment factors.
- Marketing price changes must be subject to role and approval workflow unless a confirmed policy grants direct editing.
- The system must retain the source, actor, approver, effective time, previous value, and new value for each price change.
- Location-, channel-, and customer-specific prices must be resolved deterministically when overlapping rules exist.
- A clear priority must determine which rule wins for overlapping effective-dated prices or promotions.
- Changes must have a configurable notice period and must not become effective outside their scheduled window.
- Marketing must receive an invalid or blocked result when an approved rule conflicts with vehicle availability or inventory policy.
- Vehicle rate and promotion calculations must integrate with inventory and booking services through versioned APIs or events.

### 5.4 Customer segments and personalization

- The system must support segments based on consented customer attributes, rental history, current eligibility, and configurable membership rules.
- The proposed initial segments are first-time, repeat, corporate, premium, high-risk, loyalty, and opt-out groups.
- Segments must be recalculated using a documented batch or event cadence and must record the source and timestamp of membership.
- Personalization must use only fields permitted by the customer's consent and applicable privacy policy.
- The system must support segment exclusions, suppression lists, size estimates, and preview recipients.
- A customer must be excluded from marketing communications when an applicable communication or channel opt-out is active.

### 5.5 Customer communications

- The system must support email, SMS, push, in-app, and call-center communication content.
- Templates must support locale, timezone, branding, accessibility requirements, and merge fields with missing-value fallbacks.
- Mandatory transactional messages must be separated from optional marketing messages.
- Messages must support automated lifecycle events and manually initiated approved sends.
- The proposed lifecycle stages are discovery, quote, booking confirmation, pre-rental, pickup, in-rental, return, and repeat-purchase.
- Customers must be able to opt in or out of marketing email, SMS, push, and other supported channels.
- Preference changes must take effect before any subsequent send and must be auditable.
- The communications service must support consent validation immediately before send.
- Messages must include required legal and unsubscribe content where applicable.
- Retained message history must include recipient, template, channel, timestamp, delivery state, and marketing consent version.
- Delivery and bounce events must be reconciled with campaign reporting without exposing sensitive customer content unnecessarily.

### 5.6 Reporting and operations

- The system must provide views, searches, quotes, bookings, completed rentals, cancellation, revenue, cost, conversion, and promotion redemption metrics.
- Metrics must support campaign, offer, channel, location, vehicle category, customer segment, coupon, and date dimensions.
- The system must distinguish unique visitors, impressions, searches, quote sessions, bookings, and confirmed rentals.
- The system must support near-real-time campaign dashboards and scheduled reports.
- The proposed default is a 5-minute aggregation target for operational dashboards and a daily scheduled reporting batch.
- Operators must be able to export CSV and JSON; XLSX is required when enabled for marketing users.
- Report timestamps and effective periods must include timezone and UTC values.
- Audit reports must show campaign, offer, price, eligibility, approval, publish, pause, and retirement actions.
- Campaign and offer changes must be effective within the configured platform SLO, proposed as less than 5 minutes after publish under normal operation.

### 5.7 Integrations

- Campaign, offer, segment, and communication data must integrate with booking, inventory, customer, payment, accounting, and external marketing platforms through authenticated APIs or events.
- Provider calls must be signed or authenticated and must support retry and rate-limit behavior.
- Incoming events must carry an idempotency key and de-duplicate repeated delivery.
- Webhook handlers must verify signatures and tolerate duplicate or out-of-order delivery.
- Integration schemas must be versioned and backward compatible.
- Integration failures must remain visible with payload metadata, error, retry count, and timestamps.
- External provider content and marketing identifiers must not become the system of record for booking or revenue data.

## 6. Audit and security requirements

- Audit history must record creation, modification, approval, rejection, publish, pause, resume, retirement, send, and export actions.
- Audit records must include actor, timestamp, before/after values, campaign or offer identifier, source event, reason, IP or service identity, and correlation ID where available.
- The audit trail must be append-only and tamper-evident.
- Segregation of duties must prevent a campaign owner from self-approving where approval policy requires a separate approver.
- Authorization must restrict campaigns and reporting by role, location, organization, and marketing team.
- Only authorized roles may view suppressed lists, sensitive segments, consent records, or raw customer export data.
- Marketing data must be encrypted at rest and in transit.
- Customer data deletion, masking, export, retention, and opt-out behavior must comply with applicable privacy regulations.
- The proposed default for campaign and communication audit retention is 7 years, configurable by jurisdiction and policy.
- Quote and booking snapshots must remain traceable to the exact offer, price rules, and discount calculation used.

## 7. Data model

Minimum entities:

- Campaign
- Offer/promotion
- Eligibility rule
- Offer snapshot
- Coupon
- Redemption
- Price rule
- Rate calendar
- Customer
- Customer segment
- Segment membership
- Communication preference
- Consent record
- Suppression record
- Message template
- Communication
- Channel delivery event
- Campaign metric
- Report/export
- Approval
- Integration event
- Audit event

Monetary fields must use integer minor units or a decimal type. They must not use binary floating-point arithmetic.

## 8. API and integration behavior

- Quote and eligibility APIs must be deterministic for the same effective-dated offer and immutable booking context.
- Writes must return stable campaign, offer, redemption, message, and audit identifiers.
- Repeated publication, eligibility evaluation, send, or webhook delivery requests must be idempotent.
- API responses must distinguish a valid offer, an ineligible offer, an unavailable offer, and a system or inventory exception.
- Provider retries must not create duplicate sends or duplicate redemption records.
- Reports must reconcile to the booking and accounting sources using stable identifiers and status mappings.
- Export payload schemas must be versioned and backward compatible.

## 9. Non-functional requirements

- Campaign management API availability target: 99.9% monthly, excluding published maintenance.
- Offer eligibility API p95 latency should be under 300 ms for standard quote operations at the agreed peak load.
- Published campaign changes should be effective in no more than 5 minutes under normal operation.
- Campaign-driven search and quote pages should return a result with p95 latency under 1 second at the agreed peak load.
- During high-demand promotions, the system must support queueing or graceful degradation rather than accepting duplicate bookings or silently dropping quote requests.
- Concurrent redemptions must not exceed coupon, customer, campaign, or budget limits.
- Daily reporting must complete within the agreed business window; the proposed target is 2 hours after source availability.
- Backups and recovery must meet a recovery point objective of 15 minutes and recovery time objective of 4 hours, subject to approval.
- Consent and opt-out updates must be durable and must take precedence over scheduled communication jobs.
- Records and integrations must retain enough correlation data for end-to-end troubleshooting without unnecessarily retaining message content.

## 10. Acceptance criteria

1. Only authorized, approved campaigns can be published.
2. A published promotion is evaluated consistently across eligible channels and locations.
3. Coupon, campaign, customer, and budget usage limits cannot be exceeded by concurrent bookings.
4. Conflicting promotions are resolved by documented priority or combination rules and expose the resulting discount.
5. Expired or paused offers are not applied and the quote explains why they are unavailable.
6. Pausing or retiring an offer does not retroactively alter an existing confirmed reservation unless an approved adjustment occurs.
7. Communication sends honor current channel consent, locale, timezone, and suppression preferences.
8. Mandatory and marketing communication messages remain correctly distinguished.
9. Each quote or booking retains the offer snapshot and traceable price calculation used.
10. Campaign reports reconcile bookings, revenue, cancellations, and redemptions to the source systems.
11. Price, campaign, and offer changes produce immutable audit records with actor and approval context.
12. Integration retries and duplicate events do not duplicate sends, bookings, redemptions, or report records.
13. Unauthorized users cannot create, approve, publish, export, or view restricted campaign data.
14. A high-demand promotion queues or degrades safely without silently losing customer requests or overselling inventory.

## 11. Open discovery decisions

These requirements must be confirmed through stakeholder interviews before detailed solution design:

1. Which campaign types and channels are in the first release.
2. Which marketing, CRM, segmentation, email, SMS, and analytics tools must integrate.
3. Authority for campaign creation, offer approval, price approval, publication, and retirement.
4. Promotion combination, stacking, and conflict-resolution policies.
5. Which discounts apply before or after taxes and optional add-on charges.
6. Usage limits, redemption budgets, overspend policy, and inventory behavior for flash sales.
7. Required customer segments and permitted personalization fields.
8. Mandatory and optional lifecycle communication templates by locale and channel.
9. Consent capture, proof, opt-out propagation, privacy, deletion, masking, and retention requirements.
10. Required campaign metrics, attribution model, report cadence, exports, and timezone conventions.
11. Promotion publishing and quote-response latency targets.
12. Peak volume, traffic peak shape, queue behavior, recovery policy, and load-test assumptions.

## 12. Delivery phases

### Phase 1: Promotion foundation

- Campaign and offer management.
- Eligibility and deterministic discount calculation.
- Approval, publication, and audit workflows.
- Booking and quote offer snapshots.
- Basic coupon and redemption limits.

### Phase 2: Customer communication

- Segment and preference management.
- Consent-aware email and SMS templates.
- Lifecycle and manual campaign sends.
- Suppression, unsubscribe, and delivery event handling.

### Phase 3: Reporting and scale

- Real-time operational dashboards.
- Revenue, conversion, cost, cancellation, and redemption reports.
- Channel and location-specific price rules.
- External CRM and marketing integrations.
- Advanced rate limiting, queueing, and high-demand controls.

## 13. Release success metrics

- 100% of published offers include a valid approval and effective-date record.
- Zero redemption oversubscription caused by concurrent booking or retry activity.
- 99% or higher of campaign-driven booking events reconcile to reporting and revenue sources.
- 100% of marketing sends are blocked or suppressed by current consent and opt-out rules.
- 100% of accepted quotes can be traced to the offer and price snapshot used.
- Campaign publishing changes meet the agreed effectiveness SLO for at least 99.9% of publishes.

## 14. Assumptions

- The rental platform remains the operational source of truth for inventory, bookings, vehicles, and locations.
- The accounting system remains the source of truth for booked revenue and adjustments.
- CRM or marketing platforms may synchronize with the marketing system but will not create booking-only pricing rules.
- Offer and price changes are effective-dated and never silently rewrite historical reservations.
- Customer contact consent and marketing opt-outs are first-class state, not derived only from channel provider status.
- The PRD is a functional baseline and does not replace jurisdiction-specific privacy or marketing-law review.
