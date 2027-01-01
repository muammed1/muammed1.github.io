# Content Sources

## Policy

`muammed1/career-knowledge-base` on `main` is the authoritative, read-only source for professional
facts. This file records concise path-level provenance only. It intentionally contains no copied
source documents, private notes, or long excerpts.

Every public career claim must remain within the scope of at least one source path below. A path
does not make every possible interpretation of a source safe to publish; the governance and
conflict files still control wording.

## Governance

| Use                                       | Source path in `muammed1/career-knowledge-base` |
| ----------------------------------------- | ----------------------------------------------- |
| Repository evidence and publication rules | `README.md`                                     |
| Source-of-truth and evidence hierarchy    | `00_SYSTEM/REPOSITORY_GOVERNANCE.md`            |
| Codex/content handling instructions       | `00_SYSTEM/CODEX_INSTRUCTIONS.md`               |
| Repository-wide conflicts                 | `00_SYSTEM/CONFLICTS_AND_UNCERTAINTIES.md`      |
| Change history and document currency      | `00_SYSTEM/CHANGELOG.md`                        |
| Project/source navigation                 | `00_SYSTEM/PROJECT_INDEX.md`                    |

## Profile and homepage

| Public topic                                                                    | Source path(s) in `muammed1/career-knowledge-base`              |
| ------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| Name, professional positioning, summary, public contact, location, availability | `01_PROFILE/MASTER_PROFILE.md`                                  |
| Professional and learning-stage skills                                          | `01_PROFILE/SKILLS.md`; `01_PROFILE/LEARNING.md`                |
| Employment chronology, title, dates, and domains                                | `01_PROFILE/CAREER_TIMELINE.md`; `01_PROFILE/MASTER_PROFILE.md` |
| Supported professional outcomes                                                 | `01_PROFILE/ACHIEVEMENTS.md`                                    |
| Education and current status                                                    | `01_PROFILE/EDUCATION.md`                                       |
| Certifications, including absence or status limits                              | `01_PROFILE/CERTIFICATIONS.md`                                  |

## Gymbo case study

All paths below begin with
`02_PROJECTS/GYMBO_KNOWLEDGE_BASE_RESTRUCTURED/`.

| Public topic                                                                    | Source path(s)                                 |
| ------------------------------------------------------------------------------- | ---------------------------------------------- |
| Project boundary and document status                                            | `00_PROJECT_INDEX.md`; `01_OVERVIEW.md`        |
| High-level system structure                                                     | `02_ARCHITECTURE.md`                           |
| Project-specific technology statements                                          | `03_TECH_STACK.md`                             |
| Relational data and reporting model                                             | `04_DATABASE/DATABASE_OVERVIEW.md`             |
| Business workflows and historical correctness                                   | `05_BUSINESS/BUSINESS_RULES.md`                |
| Supported functional scope                                                      | `06_FEATURES/FEATURE_CATALOG.md`               |
| Dahua attendance integration and identity mapping                               | `07_INTEGRATIONS/HARDWARE_INTEGRATION.md`      |
| Deployment evidence and operational limits                                      | `08_OPERATIONS/DEPLOYMENT.md`                  |
| Monolith, ledger balance, price versioning, views, and polling decisions        | `09_ENGINEERING/ENGINEERING_DECISIONS.md`      |
| Consistency, reporting, latency, traceability, and resource challenges          | `09_ENGINEERING/TECHNICAL_CHALLENGES.md`       |
| Transactions, reporting views, polling, duplicate handling, and tradeoffs       | `09_ENGINEERING/SOLUTIONS_AND_TRADEOFFS.md`    |
| Individual-contribution evidence boundaries                                     | `10_CAREER/PROJECT_CONTRIBUTION_FACTS.md`      |
| Conservative system-design discussion                                           | `10_CAREER/SYSTEM_DESIGN_TALKING_POINTS.md`    |
| Adoption, screen/schema, RBAC, audit, accounting, and synchronization conflicts | `11_GOVERNANCE/CONFLICTS_AND_UNCERTAINTIES.md` |

## Visuals and resume

| Public surface                         | Provenance rule                                                                                                                                                                                       |
| -------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Gymbo system-context illustration      | Derived only from `02_ARCHITECTURE.md`, `06_FEATURES/FEATURE_CATALOG.md`, and `10_CAREER/SYSTEM_DESIGN_TALKING_POINTS.md`; it is labeled as an illustration, not a product screenshot                 |
| Attendance/reporting-flow illustration | Derived only from `07_INTEGRATIONS/HARDWARE_INTEGRATION.md`, `09_ENGINEERING/SOLUTIONS_AND_TRADEOFFS.md`, and `10_CAREER/SYSTEM_DESIGN_TALKING_POINTS.md`; timing guarantees are intentionally absent |
| HTML resume                            | Composed from the profile sources above and the conservative contribution boundaries in `10_CAREER/PROJECT_CONTRIBUTION_FACTS.md`                                                                     |
| Social preview and MZ monogram         | Original portfolio branding; no biographical or product-evidence claim                                                                                                                                |

## Update rule

When a source changes, review the corresponding structured data or content entry, this mapping,
and `CONTENT_GAPS.md` together. If a source remains ambiguous, omit the exact claim or use the
most conservative wording; never silently combine conflicting versions.

## December 2026 career update

The project and employment records dated December 2026 supersede older narrative-only statements.
Public copy uses bounded summaries, without links to private implementation.

| Public topic                                               | Source path in the career knowledge base                                                                                                                                     |
| ---------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 4Automata role, progression and framework attribution      | `01_PROFILE/EXPERIENCE/4AUTOMATA/00_EXPERIENCE_INDEX.md`, `01_ROLE_AND_SCOPE.md`, `SOURCE_MAP.md`                                                                            |
| Configurable depreciation, laboratory and Oracle work      | `01_PROFILE/EXPERIENCE/4AUTOMATA/03_FIXED_ASSETS.md`, `04_LABORATORY.md`, `05_ORACLE_AND_SERVICES.md`                                                                        |
| Gymbo stack, shared contribution and reported adoption     | `02_PROJECTS/GYMBO_KNOWLEDGE_BASE_RESTRUCTURED/03_TECH_STACK.md`, `10_CAREER/PROJECT_CONTRIBUTION_FACTS.md`, `11_GOVERNANCE/SOURCE_REVIEW.md`                                |
| Sabeeka scope and architecture                             | `02_PROJECTS/SABEEKA/00_PROJECT_INDEX.md`, `01_SCOPE.md`, `02_ARCHITECTURE.md`                                                                                               |
| Sabeeka business decisions and local verification          | `02_PROJECTS/SABEEKA/04_CALCULATION.md`, `05_POSTING.md`, `06_OPENING_INVENTORY.md`, `07_STOCK_READS.md`, `09_PARTY_ACCOUNTS.md`, `10_VERIFICATION.md`, `11_CONTRIBUTION.md` |
| Presidential Governance design, validator and case studies | `02_PROJECTS/PRESIDENTIAL_GOVERNANCE/00_PROJECT_INDEX.md`, `02_WORKFLOW.md`, `04_VALIDATOR.md`, `07_SABEEKA_CASES.md`, `08_VALIDATION.md`, `09_CONTRIBUTION.md`              |
| Academic status                                            | `01_PROFILE/EDUCATION.md` and owner-confirmed final-year status and expected graduation end of 2027                                                                          |

## January 2027 demo evidence

Owner-supplied captures dated January 1, 2027 show isolated local application instances with synthetic data. The author supplied publication permission for the work and its demo materials. These assets do not establish a deployed version, live client data, performance, hardware verification or production adoption. The attached PDFs are original public portfolio presentations based on the approved screenshots, existing public case studies and the accompanying demo context, not copies of private source documents.

| Public asset                                       | Demo source                                                             |
| -------------------------------------------------- | ----------------------------------------------------------------------- |
| `src/content/projects/images/sabeeka-purchase.png` | Sabeeka demo `cover.png`                                                |
| `src/content/projects/images/sabeeka-stock.png`    | Sabeeka demo `04-stock-balances.png`                                    |
| `src/content/projects/images/gymbo-attendance.png` | Gymbo demo `04-attendance-analysis.png`                                 |
| `src/content/projects/images/gymbo-finance.png`    | Gymbo demo `05-finance-dashboard.png`                                   |
| `public/assets/portfolio/sabeeka-case-study.pdf`   | Original public case study using owner-authorized Sabeeka demo captures |
| `public/assets/portfolio/gymbo-case-study.pdf`     | Original public case study using owner-authorized Gymbo demo captures   |
