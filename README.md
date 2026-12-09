# Credit Atlas

**Credit Risk Intelligence & Decision Support Platform**

Credit Atlas collects lender-published product, rate, fee and eligibility data for US banks and credit unions, ties every value to a verbatim source quote, and answers one question well: **which lenders can this borrower realistically qualify for, and on what evidence?**

This repository is a public showcase: architecture, verification design and an API tour. The dataset, source pipeline and web app are private.

---

## At a glance (verified from the current build)

| Metric | Value |
| --- | --- |
| Institutions covered | **3,126** (2,598 credit unions, 490 banks, 38 fintech lenders) |
| Loan products | **9,770** |
| Deposit products | **2,037** |
| Fee schedules | **82** |
| Parsed APR values | **5,554** (3,639 exact, 1,915 ranges) across **951** lenders |
| Institutions with structured eligibility rules | **2,268** |
| Membership barriers flagged | **716** |
| Membership barrier split, credit unions (verifier-confirmed) | **B=0: 1,205** explicit (**1,503** incl. silence-based) · **B=1: 992** · **B=2: 227** · **B=3: 10** |
| Membership barrier, banks and fintech lenders | banks **N/A by design** (489 classified) · fintech lenders **38**, all B=0 |
| Regulator records reconciled | **765** |
| Duplicate record IDs | **0** (enforced across all record classes) |
| Source quotes SHA-256 hash-verified | **100%** |
| Automated regression tests per release | **39** |

During research for this project across 2,500+ credit unions and 490 banks, I found only 10 institutions that prevented automated collection of their data - and just 4.5% of banks published data clean enough to pass full verification. These are the flaws AI-driven fraud is built to exploit: the FBI reports $16B in cybercrime losses in 2024 alone, with GenAI fraud projected to reach $40B by 2027.

**Roadmap (targets, not yet shipped):** 6,000+ institutions, 25,000+ products, 10,000+ parsed APRs, 100,000+ verified data points.

## Why it exists

Comparing lenders today means reading dozens of rate tables and membership pages by hand. Marketing pages say "rates as low as"; eligibility pages say "membership open to". Credit Atlas turns both into structured, quotable records so a borrower can be screened against *published* criteria before rates are ever compared.

## Architecture

Data flows through a multi-agent pipeline in which collection, parsing, verification and integration are separate stages, and no number enters the database without evidence.

![Architecture](docs/architecture.png)

## Verification design

- **Evidence first.** Every rate, fee and rule carries a verbatim quote, source URL, fetch timestamp and SHA-256 hash. Parsed numbers additionally carry span offsets into the quote, so each digit can be traced to its exact position in the source text.
- **Patch integrity gates.** Updates arrive as patch bundles that are matched by row ID and re-asserted against the stored quote spans before ingest. Any mismatch is skipped and reported, never forced.
- **Regulator reconciliation.** Institution identity is cross-checked against 765 regulator records.
- **Zero duplicates.** ID uniqueness is enforced across every record class and checked in tests.
- **Deterministic builds.** The database rebuilds from seeds and patches alone; the same inputs always produce the same database, which is what makes checksum-verified backups meaningful.
- **Conservative evaluation.** Undisclosed criteria stay *unknown*, never silently treated as pass or fail. A lender that publishes no DTI cap does not pass DTI screening; it reports "criteria not published".
- **Privacy by construction.** Borrower inputs to the matching endpoint are evaluated in memory, never stored or logged. The API binds to localhost and requires a bearer token.

## API surface

| Endpoint | Purpose |
| --- | --- |
| `GET /v1/health` | Liveness and released-batch count |
| `GET /v1/batches` | Release history with per-batch record counts and ledger hashes |
| `GET /v1/institutions` | Search institutions by name, state, county or ZIP service area |
| `GET /v1/institutions/:id` | Full profile: geography, products, rules, barriers, rates, all with quotes and hashes |
| `POST /v1/match` | Screen a borrower profile against published criteria; returns eligible / possible / unlikely / criteria-not-published buckets with per-rule reasons |
| `GET /v1/compare` | Side-by-side product comparison |
| `GET /v1/export` | Export the current released view |

## The app (private beta)

![Credit Atlas home](docs/screenshots/app-home.png)

Every record looks like this: product, geography, published rate and rules, each with its source quote.

![Sample record, demo data](docs/screenshots/sample-record.png)

One match call screens the borrower against every product's published criteria and returns per-rule results.

![Eligibility match, demo data](docs/screenshots/api-match.png)

## Tech stack

Node.js (`node:sqlite`, `node:test`) · SQLite (Postgres-portable schema) · GitHub · Vercel (private, authenticated deployment)

## Highlights

- Designed a borrower-eligibility and credit-risk screening framework across 2,275 US banks and credit unions, covering 11,889 loan, deposit and fee products. Converted underwriting criteria, membership rules and 5,554 source-quoted APRs into a ranked view of lenders a borrower can qualify for.
- Built the platform's QA and data-governance layer with a multi-agent architecture, Node.js, SQLite and Vercel: SHA-256 hash-verified every source quote, enforced 0 duplicate records across 20,000+ entries and ran 39 automated regression tests per release.

## Status

Private beta. The dataset, source pipeline and web app are not public. Nothing in this repository includes lender data, raw quotes from real sources, or credentials.
