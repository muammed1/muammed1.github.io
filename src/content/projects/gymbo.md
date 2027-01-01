---
title: Gymbo
summary: A gym-management platform connecting operational, financial, reporting, and biometric-attendance workflows.
role: Software engineer and architecture contributor (two-person team)
published: true
featured: true
order: 2
status: deployed
privacy: private
technologies:
  - PHP and Laravel
  - MySQL
  - Blade and Bootstrap
  - JavaScript
  - Relational database
  - Dahua biometric devices
  - PDF and Excel reporting
capabilities:
  - Business workflow design
  - Ledger-based financial records
  - Relational database architecture
  - Operational and financial reporting
  - Biometric attendance-device integration
gallery:
  - image: ./images/gymbo-attendance.png
    alt: Gymbo attendance analysis with hourly charts and a distribution chart.
    caption: Attendance analysis in an isolated local demo using synthetic data.
  - image: ./images/gymbo-finance.png
    alt: Gymbo financial dashboard with income and operating-expense summary.
    caption: Financial dashboard in an isolated local demo using synthetic data.
seo:
  title: Gymbo engineering case study
  description: A documentation-led case study of Gymbo's membership, financial, reporting, and Dahua biometric-attendance workflows.
---

[Download the illustrated case study (PDF)](/assets/portfolio/gymbo-case-study.pdf)

> **Evidence policy:** This case study uses the most conservative wording supported by the
> available project documentation, owner confirmations and a review of a private source revision.
> Deployed revisions and production runbooks are not available for public inspection. The gallery contains isolated local-demo screenshots with synthetic data. The diagrams are
> original architecture and workflow illustrations, not product screenshots or a detailed ERD.

## Project overview

Gymbo is documented as a centralized web application for recurring gym operations: subscribers
and memberships, prices and payments, attendance, physical resources, and management reporting.

The owner confirmed the application stack and use at multiple facilities. The exact deployed
revisions and production topology remain undocumented. The useful engineering story is therefore the way
business state moves through the system, not an unsupported framework or infrastructure label.

### What is documented

- Subscriber, subscription, pricing, finance, attendance, locker, trainer, dashboard, report, and
  permission concerns are described at a high level.
- Financial movements are represented as debit and credit records.
- Historical prices remain associated with the subscriptions that used them.
- Relational data and reporting views support operational screens and exports.
- Dahua biometric devices participate in the attendance workflow.

### What is not established

Hosting, API contracts, deployed runtime versions, deployment topology and measured test
coverage are not claimed here.

## Business context

A gym-management system is more than a directory of members. A subscription carries a price at a
point in time; a charge changes the member's financial position; a payment changes it again; and
an attendance event must be associated with the correct internal person.

Gymbo's documented rules connect these concerns while preserving traceability. Rather than storing
only a mutable balance or replacing old prices, the system is described in terms of financial
movements and historical price versions.

1. **A subscription creates a debit record.** The charge contributes to a balance derived from
   ledger entries.
2. **A payment creates a credit record.** The new movement contributes to the same calculated
   balance.
3. **A price change creates historical separation.** Existing subscriptions retain their
   documented price version.

## Contribution boundary

I worked in a two-person team, contributing to both development and architectural decisions. The
work covered business rules, relational data and reporting, financial workflows and attendance.
Individual ownership of every implementation is not claimed.

## Functional scope

The documented surface spans daily administration, commercial records, physical resources, and
management information.

### Subscribers and memberships

Subscriber records, membership types, durations, and subscription management are part of the
described operational scope.

### Pricing history

Versioned pricing preserves the value attached to a historical subscription when the current offer
changes.

### Financial records

Debit and credit movements support a ledger-derived member balance.

### Attendance

Internal attendance records are synchronized from Dahua biometric-device logs.

### Resources and staff

Locker and trainer management are included in the documented operational scope.

### Decision support

Dashboards, reports, database views, and optional PDF or Excel export make operational information
available for management workflows.

These capabilities are documented in project descriptions and selected private source checks. Role-based permissions are documented only at a high level, without a publishable
permission matrix.

## System structure

The case-study material characterizes Gymbo as a modular monolithic web application. Operational
business functions run through an application layer, state is held in a relational database, and
reporting projections are provided through database views.

Dahua attendance synchronization is described behind a dedicated service layer. “Dedicated”
describes responsibility separation; it does not establish an independently deployed microservice.

![Gymbo system context: users access a web application that applies business rules and stores operational records in a relational database. Reporting views support dashboards and PDF or Excel exports. Dahua attendance devices connect through a dedicated integration service layer.](/assets/diagrams/gymbo-system-context.svg)

_High-level system context reconstructed from documented boundaries. Deployment topology is deliberately excluded._

> **Architecture boundary:** The evidence does not support microservices, Clean Architecture,
> Domain-Driven Design, or event-driven architecture labels.

## Data and reporting design

Older project records describe 23 tables and 15 reporting views. A December 2026 source review
of the SaaS development line counted 39 distinct table definitions and 15 view names. These
are revision-specific migration counts, not measurements of deployed client databases. The
portfolio avoids publishing private schema details.

### Operational records

Operational records hold day-to-day state across subscriber, subscription, pricing, finance,
attendance, locker, trainer, and user or role domains.

### Reporting views

Report-oriented projections support screens and optional PDF or Excel output without redefining
operational state.

### Derived financial balance

Subscription debits and payment credits contribute traceable movements from which a balance is
calculated.

### Historical price integrity

Price versioning prevents a current-price update from rewriting the value associated with an
earlier subscription.

## Engineering decisions

The strongest documented decisions favor traceability, historical correctness, and explicit domain
safeguards.

### Derive balance from movements

Debit and credit events remain the source of the calculated balance instead of presenting a
balance as an unexplained mutable number. Refund, reversal, discount, and correction behavior is
undocumented.

### Version prices

The price context of an existing subscription remains intact when the current offer changes.
Version activation, locking, and manual overrides are undocumented.

### Persist attendance idempotently

The inspected development revision uses first-or-create behavior keyed to the mapped subscriber
and attendance time, so repeated observations can resolve to the same attendance record.
Concurrent ingestion behavior and installed scheduling remain unverified.

### Reject conflicting assignments

The sources describe rules preventing overlapping subscriptions and conflicting locker
assignments. Conditions, exception paths, and enforcement layers are unavailable.

## Biometric device integration

The documented flow reaches a Dahua device, polls its raw attendance logs, maps each device user to
an internal subscriber, persists the event idempotently, and evaluates or flags subscription
eligibility.

This is an identity and data-quality boundary as much as a hardware boundary: external identifiers
and repeated observations must resolve to stable internal records.

![Six-step attendance workflow: reach a Dahua device, poll raw logs, map the device user to an internal subscriber, persist the attendance record idempotently, evaluate subscription eligibility, and make the record available to reporting.](/assets/diagrams/gymbo-attendance-flow.svg)

_Attendance synchronization and reporting flow. A log-pull command is documented; real-time delivery and
physical gate control are not._

> **Integration boundary:** Device models, protocol or SDK, authentication, polling schedule,
> retry strategy, clock synchronization, provisioning, network topology, and physical access
> control are undocumented.

## Challenges and trade-offs

The sources reveal practical tensions even where implementation details remain private.

| Engineering tension | Documented response | Known boundary |
| --- | --- | --- |
| The same device log may be observed again | First-or-create, idempotent persistence | Subscriber and timestamp key inspected; concurrency and live scheduling unverified |
| A device identity differs from a business identity | Map the device user to an internal subscriber | Provisioning and mismatch recovery unavailable |
| Prices change while history must remain stable | Associate subscriptions with a price version | Activation and override rules unavailable |
| Operational storage and report reading have different needs | Use database views for reporting projections | View definitions and refresh behavior unavailable |
| Assignments can conflict across time or resources | Reject subscription overlap and locker conflicts | Validation and transaction boundaries unavailable |

## Results and current status

The credible result is a documented operational capability set; numerical impact and
infrastructure maturity are not inferred.

- **Supported — connected operational workflows.** The sources describe subscriber, membership,
  financial, attendance, resource, dashboard, and reporting capabilities in one system.
- **Owner-confirmed adoption.** In December 2026, three active clients and three active facilities
  were reported. Installed revisions and independent production verification remain undocumented.
- **Undocumented — operational topology.** Hosting, environments, tenancy, release, rollback,
  backup, and recovery procedures are not available.
- **Not claimed — quality metrics.** No public performance, availability, traffic, security, or
  test-coverage guarantees are inferred.

## Privacy and source availability

The production interface and implementation remain private, so this portfolio distinguishes
evidence from illustration.

### What is shown

- Conservative summaries of documented capabilities.
- Original high-level architecture and workflow diagrams.
- Local-demo interface screenshots captured with synthetic data; physical-device testing was excluded.
- Explicit limits wherever implementation evidence is absent.

### What is withheld or unavailable

- Private source code and proprietary implementation detail.
- Production data, client-sensitive information, and credentials.
- Production screenshots, detailed schema, and deployment topology.

The gallery demonstrates the local application with synthetic data; it is not evidence of deployed versions or production performance.

Deeper technical publication would require permission to share sanitized schema, API contracts,
device documentation and operating runbooks.

## Related engineering skills

These are themes evidenced by the documentation, not a claim that every global profile skill or
technology was used in Gymbo.

- **Business-rule modeling:** Translate subscriptions, payments, eligibility, and conflicts into
  explicit behavior.
- **Relational data reasoning:** Separate durable operational state from report-oriented
  projections.
- **Historical correctness:** Preserve prior commercial meaning as current pricing changes.
- **Systems integration:** Map an external device identity into a consistent internal attendance
  record.
- **Idempotent ingestion:** Make repeated polling safe against duplicate event persistence.
- **Evidence-conscious communication:** Explain architecture without filling private or
  undocumented gaps with assumptions.
