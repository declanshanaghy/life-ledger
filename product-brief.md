# LifeLedger
## Product Requirements Document

> **One-liner:** A financial command center that consolidates investments, insurance, and daily cash flow into a single automated dashboard — with proactive guidance for families and individuals.

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Problem Statement & Opportunity](#2-problem-statement--opportunity)
3. [User Requirements & Stories](#3-user-requirements--stories)
4. [Functional Requirements](#4-functional-requirements-moscow)
5. [Onboarding & Account Linking](#5-onboarding--account-linking)
6. [Data Freshness & Sync Contract](#6-data-freshness--sync-contract)
7. [Cash Flow Aggregation & Data Privacy](#7-cash-flow-aggregation--data-privacy)
8. [Reminder Engine](#8-reminder-engine)
9. [Financial Document Handling](#9-financial-document-handling)
10. [Joint Accounts & Shared View](#10-joint-accounts--shared-view)
11. [Freemium Model](#11-freemium-model)
12. [Regulatory & Compliance](#12-regulatory--compliance)
13. [Out-of-Scope — v1](#13-out-of-scope--v1)
14. [Success Metrics](#14-success-metrics--analytics)
15. [Risk Assessment](#15-risk-assessment--mitigation)

---

## 1. Executive Summary

### Vision

LifeLedger is a comprehensive financial command center designed to consolidate investments, insurance, and daily cash flow into a single automated dashboard, empowering families and individuals with proactive financial health guidance.

### Success Definition

| Target | Metric |
|--------|--------|
| Retention | 40% Day-30 retention rate |
| Engagement | 4+ linked accounts per user |
| Timeframe | Within first 6 months of launch |

### Strategic Alignment

| Pillar | Detail |
|--------|--------|
| Business Goal | Rapid user growth through a freemium model with a clear paid upgrade path |
| Market Opportunity | Bridges the gap between spending trackers and investment platforms by including insurance and protection products |
| Resource Plan | Lean 6-month development cycle using a small, cross-functional agile team |
| Launch Geography | US-first via Plaid. UK and EU coverage available from launch via Salt Edge. All product decisions must support multi-region operation from day one. |

---

## 2. Problem Statement & Opportunity

### The Problem: Financial Fragmentation

Managing personal net worth today requires jumping between **5–10 separate apps** — banking, brokerage, car loans, insurance. This fragmentation causes:

| Symptom | Impact |
|---------|--------|
| **Hidden Costs** | Missing insurance renewals or vehicle compliance deadlines leads to fines |
| **Inefficiency** | No holistic view of incomings vs. outgoings across platforms |
| **Stagnant Assets** | Idle cash sits uninvested rather than redirected to high-yield options |

### The Opportunity

With the rise of Open Banking and AI, there is a significant competitive gap for a **Life Management** tool that doesn't just track data — it anticipates needs:

> *"Your vehicle registration is due in 14 days. Your current cash balance can cover this."*

---

## 3. User Requirements & Stories

### Primary Personas

| Persona | Goals | Pain Points |
|---------|-------|-------------|
| **The Busy Couple** | Family planning, shared expenses, joint goal tracking | Fragmented view of joint vs. private bills; no single source of truth for household finances |
| **The Student** | Budgeting and avoiding debt | Overspending on subscriptions; low financial literacy; no reminders for small recurring costs |
| **The Retiree** | Asset protection and drawdown tracking | Complex interfaces of traditional brokerage apps; anxiety about missing renewal deadlines |

### Core User Stories

| Theme | Story |
|-------|-------|
| **Consolidation** | As a user, I want to link all my financial accounts so that I can see my true net worth in one place. |
| **Proactive Alerts** | As a vehicle owner, I want to be alerted when my registration, roadworthiness certificate, or insurance is expiring so that I avoid fines. |
| **Smart Allocation** | As an investor, I want AI-driven suggestions on where to put surplus cash so that my money works harder. |
| **Shared View** | As one half of a couple, I want to share a household view with my partner while keeping my personal accounts private. |
| **Manual Override** | As a user, I want to manually enter dates and amounts when automated data is unavailable so that my ledger is always complete. |
| **Privacy Confidence** | As a user, I want to know that my individual transaction details are never shared with advertisers or third-party analytics services so that I trust the product with my financial data. |

---

## 4. Functional Requirements (MoSCoW)

### Must Have

| Feature | Description |
|---------|-------------|
| **Secure Account Linking** | Connection to banks and brokers via Plaid (primary aggregator, US/Canada/EU coverage) and Salt Edge (secondary aggregator, UK/EU Open Banking coverage). Users see a single unified linking experience regardless of which aggregator serves their institution. |
| **Automated Ledger** | Categorised view of income vs. expenses, derived from aggregated cash flow statistics where available; raw transaction access used only as fallback (see Section 7) |
| **Net Worth Dashboard** | Single-screen snapshot of total assets and liabilities across all linked accounts |
| **Reminder Engine** | Push and email notifications for vehicle registration renewals, roadworthiness inspections (e.g. MOT in the UK/Ireland, smog check in North America), and insurance policy renewals |
| **Manual Entry** | User can manually add any account, balance, date, or document that cannot be automated |
| **GDPR / Privacy Consent Flows** | Explicit consent capture at account creation; data deletion on request within 30 days |
| **Encryption at Rest and in Transit** | AES-256 encryption for all stored user data with encryption keys owned and managed exclusively by LifeLedger — not delegated to any third-party SaaS provider. TLS 1.2+ for all data in transit. |

### Should Have

| Feature | Description |
|---------|-------------|
| **Financial Document OCR** | Scan or photograph any financial account statement, policy document, or certificate (e.g. insurance policies, investment statements, loan agreements) to extract account details, policy numbers, provider, and expiry dates. Manual correction flow required for every OCR result. |
| **Joint Accounts / Shared View** | Invitation-based household view allowing partners to share selected accounts and goals |
| **AI Financial Insights** | Plain-language summaries of spending patterns and surplus cash opportunities |
| **Re-authentication Prompts** | Clear in-app prompts when account access consent windows expire, with one-tap renewal |

### Could Have

| Feature | Description |
|---------|-------------|
| **Brokerage Integration** | Read-only connection to investment platforms (e.g. Hargreaves Lansdown, Fidelity, Robinhood) for portfolio visibility |
| **Subscription Tracker** | Auto-detected recurring charges with one-tap cancellation guidance |
| **Savings Goal Tracker** | Named savings pots mapped to real accounts with progress visualisation |
| **Bring Your Own Key (BYOK)** | Sophisticated users can upload their own public key to be used for encryption at rest, replacing LifeLedger-managed keys for their data |

### Won't Have (v1)

| Feature | Rationale |
|---------|-----------|
| **Payment Initiation** | Requires separate regulatory authorisation (e.g. FCA PIS licence in the UK); out of scope until v2 |
| **Tax Return Filing** | Specialist regulated territory; deferred |
| **Crypto Wallet Linking** | API landscape fragmented and compliance risk high; deferred |
| **Pension / Retirement Account Aggregation** | Specialist aggregator APIs (e.g. Origo in the UK) require separate commercial contracts; deferred |
| **In-App Chat / Support** | Human support out of scope; FAQ and email support only |

---

## 5. Onboarding & Account Linking

### Regional Scope and API Availability

| Region | Status | Primary Aggregator |
|--------|--------|--------------------|
| United States | Supported at launch — broad bank and brokerage coverage | Plaid |
| Canada | Supported at launch — major banks covered | Plaid |
| United Kingdom | Supported at launch — broad coverage via Open Banking mandate | Salt Edge |
| Republic of Ireland | Partial at launch — major banks covered, credit unions limited | Salt Edge |
| European Union | Partial at launch — PSD2 coverage varies by country; per-country consent UX variation required | Salt Edge |

Coverage gaps are a known constraint: not every institution will be connectable at launch. Users must always be able to add accounts manually as a fallback. The institution search UI filters to only show institutions confirmed available in the user's detected region.

### The Account Linking User Experience

The OAuth / Open Banking consent flow is a multi-step process that the product must design around, not hide from users. The realistic steps are:

| Step | What Happens | User Experience Requirement |
|------|-------------|------------------------------|
| 1. Select institution | User searches and selects their bank from a list | The list must show only institutions confirmed as available in the user's region |
| 2. Redirect to institution | User is sent to their bank's own login screen | LifeLedger must clearly tell users they are leaving the app and going to their bank |
| 3. Bank authentication | User logs in and explicitly approves sharing specific data | The permission screen is controlled by the bank, not by LifeLedger |
| 4. Return and confirmation | User is returned to LifeLedger with the connection confirmed | LifeLedger must confirm which accounts and data types were successfully connected |
| 5. Re-authentication | Consent windows vary by region and aggregator (90 days under UK Open Banking rules; varies in US) | The app must notify users 7 days before expiry and make renewal a single tap |

### Onboarding Flow Requirements

| Requirement | Detail |
|-------------|--------|
| **Minimum viable onboarding** | A user must be able to complete onboarding with zero linked accounts (manual-only mode) |
| **Progressive linking** | Accounts can be added at any time, not only during initial setup |
| **Failure handling** | If a bank connection fails or is declined, the user receives a clear explanation and is offered the manual entry path |
| **No third-party credential storage** | LifeLedger never stores the user's bank username or password. All authentication is handled by the institution via OAuth |
| **Connection status** | Dashboard must show the last-synced timestamp and connection health for every linked account |

---

## 6. Data Freshness & Sync Contract

### What the Product Promises Users

LifeLedger is a **read-only view** of financial data, not a real-time payment system. Data freshness must be communicated honestly to users at all times.

| Data Type | Realistic Refresh Cadence | User-Facing Promise |
|-----------|--------------------------|---------------------|
| Current account balance | Up to 4–12 hours, depending on the institution | "Updated within the last 12 hours" |
| Cash flow summary (income vs. expenses) | Up to 24 hours | "Cash flow figures from the last 24 hours may not appear" |
| Investment portfolio value | Daily close price for most providers | "Reflects yesterday's closing prices" |
| Insurance / vehicle dates | User-entered or OCR-extracted; static until changed | "Last updated [date]" shown on each entry |

### Stale Feed Behaviour

| Scenario | Product Behaviour |
|----------|-------------------|
| Connection healthy | Show balance with last-sync timestamp |
| Feed stale (>24 hours, connection still active) | Show last known balance with a visible stale indicator. Do not hide or zero out the balance. |
| Connection broken (consent expired or revoked) | Show a prominent reconnect prompt. Display last known balance labelled "Last known — reconnect to update." |
| Institution API unavailable (outage) | Show last known balance with an outage notice. No alerts or net worth changes triggered during a known outage. |

### Manual Override

When automated data is unavailable or incorrect, users can manually override any balance or date. Manual values are visually distinguished from automated values (e.g. "Manually entered — [date]").

---

## 7. Cash Flow Aggregation & Data Privacy

### The Privacy Commitment

Users are understandably concerned that a financial app can read every transaction in detail. LifeLedger makes the following commitment, visible to users in the product:

> **"LifeLedger does not share your individual transaction details with advertisers, data brokers, or third-party analytics services. Where your bank supports it, we use aggregated statistics — not your raw transactions — to calculate your income and spending summaries."**

This commitment is not just a marketing claim. It is a product requirement that shapes how data is fetched and processed (see requirements below).

### Aggregated Statistics — Preferred Approach

Both Plaid and Salt Edge expose aggregated cash flow statistics endpoints in addition to raw transaction feeds. These endpoints return pre-computed summaries (total income, total expenses, spending by category, balance trends) without requiring the application to receive or store individual transaction records.

| Aggregator | Aggregated Endpoint Availability | Notes |
|------------|----------------------------------|-------|
| Plaid | Available via Plaid Check (Base Report, Cash Flow Updates, Network Insights) | Designed for income verification and cash flow analysis; returns attributes not raw transactions |
| Salt Edge | Available via Data Enrichment reports (balance, income, expense, expense_categories, income_categories, inbound_transfers, outbound_transfers) | Report-based model; covers the same summary data needed for the Automated Ledger |

### Product Requirements for Data Minimisation

| Requirement | Detail |
|-------------|--------|
| **Prefer aggregated endpoints** | The Automated Ledger must be built against aggregated statistics endpoints wherever the aggregator supports them for a given institution. Raw transaction access is the fallback only. |
| **No raw transactions to third-party analytics** | Where raw transaction data must be fetched (e.g. for subscription detection on institutions without aggregated endpoints), that data is categorised on LifeLedger's own infrastructure. It is never forwarded to third-party analytics, advertising, or data enrichment services. |
| **Subscription detection from transactions** | The Subscription Tracker feature (Could Have) requires raw transaction access to detect recurring charges. This must be performed server-side within LifeLedger's own environment. The results (subscription name, amount, frequency) are what get stored and shown to the user — not the raw transaction records. |
| **Transparency in UI** | For each linked account, the UI must indicate whether that account is connected via aggregated statistics or raw transaction access, so users understand what data is being fetched. |
| **No behavioural profiling for advertising** | LifeLedger will not use transaction or spending data to build advertising profiles or sell data segments. This must be reflected in the privacy policy. |

---

## 8. Reminder Engine

### What Events the Reminder Engine Covers

| Event Type | Source of Date | Data Entry Method |
|------------|---------------|-------------------|
| Vehicle registration renewal (e.g. VED / vehicle excise duty in the UK, registration sticker renewal in North America) | Government vehicle records API where available (e.g. DVLA VES API in the UK); manual entry for other regions | Automated for supported regions — user enters vehicle registration number; system fetches due date. Manual entry for unsupported regions. |
| Roadworthiness inspection (e.g. MOT in the UK/Ireland, smog check / emissions test in North America, TUV in Germany) | Government vehicle records API where available (e.g. DVLA VES API in the UK); manual entry for other regions | Automated for supported regions; manual entry for others |
| Vehicle insurance renewal | OCR extraction from policy document, or manual entry | Semi-automated with mandatory manual confirmation |
| Home / property insurance renewal | OCR extraction or manual entry | Semi-automated with mandatory manual confirmation |
| Life / income protection policy renewal | Manual entry only | Manual — no reliable automated source in v1 |
| Subscription renewals | Auto-detected from transaction history | Automated — surfaced as suggestion; user confirms |

### Government Vehicle Records APIs

Where a government vehicle records API is available in the user's region, LifeLedger uses it to fetch roadworthiness and registration due dates automatically. The DVLA Vehicle Enquiry Service (VES) API is the confirmed source for UK-registered vehicles. Other regions require manual entry in v1.

Key constraints applicable to all government vehicle records APIs:
- Coverage is limited to vehicles registered in the supported jurisdiction. Vehicles from other countries require manual entry.
- The API returns the due date; it does not send proactive notifications. LifeLedger's own scheduler drives all notification timing.
- If the API is unavailable, no reminder is set until the user manually confirms the date.

### Reminder Notification Rules

| Rule | Detail |
|------|--------|
| **Default lead times** | 30 days, 14 days, and 7 days before any expiry date |
| **User control** | Users can customise lead times and mute any reminder |
| **Notification channels** | Push notification (primary) + email (secondary). SMS is out of scope for v1. |
| **Missed renewal** | If a due date passes without user action, a "This may have expired" alert is shown in-dashboard |
| **No advice** | The Reminder Engine does not recommend providers or products. It only informs. |

---

## 9. Financial Document Handling

### Scope

Financial Document OCR covers any document that establishes a financial relationship, obligation, or date-critical event. This includes but is not limited to:

- Insurance policies (vehicle, home, life, travel, income protection)
- Investment account statements
- Loan agreements and mortgage offer letters
- Certificates of coverage or policy schedules

The feature is not limited to insurance. Any document a user wants to track in LifeLedger can be uploaded for OCR extraction.

### Priority Reassessment

Financial Document OCR is listed as "Should Have" in the MoSCoW table. However, without it, the Reminder Engine can only cover vehicle compliance dates automatically. Insurance renewal alerts — a core user value proposition — depend on OCR or manual entry being reliable.

The decision: **OCR is elevated to a core workflow, but it must always be paired with a mandatory user-confirmation step.** The product never acts on an OCR-extracted date without the user reviewing and confirming it. This removes the risk of incorrect reminders caused by OCR errors, while still saving users the effort of typing out document details.

### Financial Document OCR User Flow

| Step | What Happens | Product Requirement |
|------|-------------|---------------------|
| 1. User uploads or photographs document | PDF upload or in-app camera capture | Both PDF and image (JPEG/PNG) accepted |
| 2. OCR extraction | System attempts to extract: provider name, policy or account number, document type, start date, expiry date | Partial extraction is acceptable; blank fields presented to user for manual completion |
| 3. Confirmation screen | User reviews all extracted fields before saving | Every field is editable. No field is saved without user seeing it. |
| 4. Saved record | Data stored against the user's document record | Displayed as "Confirmed [date]" to show user reviewed it |

### OCR Failure Handling

| Scenario | Product Behaviour |
|----------|-------------------|
| Document unclear or low quality | Show a prompt to retake or upload a clearer version. Offer to proceed with manual entry. |
| OCR cannot extract expiry date | All other fields shown; user fills in expiry date manually. |
| Handwritten documents | Flag as "may be inaccurate" and route directly to manual confirmation flow. |

### Document Storage

Uploaded documents are stored encrypted and associated with the user's account. Users can delete individual documents at any time. Document storage is a paid-tier feature (see Freemium Model).

---

## 10. Joint Accounts & Shared View

### Sharing Model

Joint / shared view is invitation-based. There is no concept of automatic account merging based on a shared bank account number.

| Concept | Definition |
|---------|-----------|
| **Household** | A named group that two or more users create together. Maximum 2 members in v1. |
| **Household View** | A combined dashboard showing accounts and goals that members have explicitly chosen to share |
| **Private Accounts** | Accounts not shared with the household. Never visible to other household members. |
| **Shared Accounts** | Accounts a user has explicitly enabled for household visibility |

### What Is Shared vs. Private

| Data | Shared in Household View | Always Private |
|------|--------------------------|---------------|
| Account name and balance | If user enables sharing for that account | |
| Cash flow summary | If user enables sharing for that account | |
| Net worth total | Optional — user chooses whether to include private accounts in household net worth | |
| Personal documents (insurance, etc.) | Only if user explicitly shares | |
| Login credentials / bank passwords | Never | Always private |
| Personal profile (email, phone, date of birth) | Never | Always private |

### Invitation Flow

| Step | Detail |
|------|--------|
| 1. Invite sent | Existing LifeLedger user sends an email invitation to a partner |
| 2. Invite accepted | Recipient accepts and their account is linked to the household |
| 3. Account selection | Each user independently chooses which of their accounts to share |
| 4. Household dashboard active | Combined view now visible to both users |

### Household Dissolution

Either user can leave the household at any time. On departure, all shared access is immediately revoked. Neither user's underlying data is deleted. A user who leaves a household returns to an individual account view.

### v1 Constraints

- Maximum 2 members per household in v1.
- No permission levels within a household (both members see the same shared view).
- No shared goals feature in v1 (deferred to v2).
- A user may only belong to one household at a time.

---

## 11. Freemium Model

### Principle

The free tier must be genuinely useful. The upgrade trigger is value realised, not feature withholding at the point of frustration.

### Free Tier

| Feature | Free Tier |
|---------|-----------|
| Linked bank accounts | Up to 2 |
| Manual accounts | Unlimited |
| Net worth dashboard | Included |
| Automated Ledger (cash flow summary view) | Included |
| Reminder Engine (vehicle registration, roadworthiness inspection) | Included |
| Policy / insurance reminders (manual entry only) | Included |
| Push and email notifications | Included |
| Privacy data export (GDPR / CCPA) | Included |

### Paid Tier (LifeLedger Plus)

| Feature | Paid Tier Only | Rationale |
|---------|---------------|-----------|
| Linked bank accounts | Unlimited (vs. 2 on free) | Each connection has aggregator API cost |
| Financial Document OCR | Paid | LLM/OCR processing cost per document |
| AI Financial Insights | Paid | LLM API cost per query |
| Document storage (uploaded policy and account documents) | Paid | Storage cost; high security overhead |
| Joint / Shared Household View | Paid | Adds complexity and support cost |
| Brokerage / investment account linking | Paid | Specialist aggregator cost |
| Data export (full transaction history) | Paid | Storage and compute cost |

### Upgrade Trigger Points

The product surfaces upgrade prompts at natural friction points, not by blocking core tasks:

| Trigger | Prompt |
|---------|--------|
| User attempts to link a 3rd bank account | "You've reached the free limit. Upgrade to link unlimited accounts." |
| User attempts to upload a financial document | "Document scanning is a Plus feature. Upgrade or enter details manually." |
| User views AI Insights teaser | "Unlock personalised financial insights with LifeLedger Plus." |

---

## 12. Regulatory & Compliance

### GDPR / CCPA Privacy Rights

LifeLedger operates under GDPR for European and UK users, and CCPA for California users. The same privacy rights are extended to all users globally as a baseline.

| Requirement | Product Behaviour |
|-------------|-------------------|
| **Lawful basis** | Consent is the lawful basis for all data processing. Users explicitly consent at registration. |
| **Consent record** | The date, version of terms, and IP address of consent is stored for every user. |
| **Right of access** | Users can download all their data (profile, accounts, cash flow summaries, documents) from the app within 30 days of request. Included in the free tier. |
| **Right to erasure** | On account deletion, all personal data is purged within 30 days. Aggregated, anonymised analytics data that cannot be re-identified is exempt. |
| **Data minimisation** | LifeLedger stores only what is necessary. Cash flow history is stored for up to 13 months on the free tier. Older data is deleted unless the user has paid tier storage. |
| **Data residency** | User data is stored in infrastructure that matches the user's region. US users: US-based infrastructure. UK/EU users: UK or EEA-based infrastructure. No cross-region data routing without explicit consent and applicable legal agreements (e.g. Standard Contractual Clauses). |

### Account Access Consent Windows

| Constraint | Detail |
|-----------|--------|
| **Consent window duration** | Varies by region and aggregator. UK Open Banking: 90 days maximum. Plaid (US): typically 90 days, varies by institution. |
| **7-day pre-expiry alert** | Users receive an in-app notification and email 7 days before a consent window expires. |
| **Expired consent behaviour** | When consent expires, data sync stops. The last known balance is displayed with a clear label and a one-tap "Renew access" button. |
| **User-initiated revocation** | Users can revoke account access consent at any time from within the app or directly via their bank. LifeLedger must support this and immediately stop syncing revoked accounts. |

### Financial Promotion Compliance

LifeLedger is not a regulated financial adviser. The product must not present AI insights or cash allocation suggestions as financial advice.

| Requirement | Product Behaviour |
|-------------|-------------------|
| **Disclaimer on all AI insights** | Every AI-generated insight includes a fixed disclaimer: "This is not financial advice. Past performance does not guarantee future results." |
| **No product recommendations** | The app may indicate that surplus cash exists and that high-yield savings accounts are available, but it does not recommend specific products or providers. |
| **No performance promises** | Marketing copy and in-app language must not promise investment returns. |

### Data Retention Policy

| Data Type | Retention Period |
|-----------|-----------------|
| Cash flow history | 13 months on free tier; unlimited on paid tier |
| Uploaded documents | Duration of account; deleted on account closure |
| Notification logs | 12 months |
| Consent records | 7 years (legal obligation) |
| Account access logs | 2 years |

---

## 13. Out-of-Scope — v1

The following are explicitly deferred. These are not oversights — they are deliberate scope boundaries to protect the 6-month delivery target.

| Item | Reason for Deferral |
|------|---------------------|
| **Payment Initiation** | Requires separate regulatory authorisation (e.g. FCA PIS licence in the UK). Deferred to v2. |
| **Pension / Retirement Account Aggregation** | Specialist aggregator APIs (e.g. Origo in the UK) require separate commercial contracts. Deferred. |
| **Crypto Wallet Linking** | Compliance landscape too volatile in v1 timeframe. Deferred. |
| **Tax Return Preparation or Filing** | Requires jurisdiction-specific regulatory authorisation. Out of scope. |
| **In-App Messaging or Live Support** | Email support only in v1. |
| **More Than 2 Household Members** | Complexity of multi-party consent and access control deferred. |
| **Shared Household Goals** | Joint savings goals require payment rails. Deferred to v2. |
| **Business / Company Accounts** | Personal accounts only in v1. |
| **SMS Notifications** | Push and email sufficient for v1. SMS cost and opt-in compliance deferred. |
| **Third-Party Data Selling or Enrichment** | Not part of the business model. Explicitly out of scope. |

---

## 14. Success Metrics & Analytics

| Metric | Description | Target |
|--------|-------------|--------|
| **Monthly Active Users (MAU)** | Primary growth KPI | — |
| **Day-30 Retention** | Users still active 30 days after registration | 40% |
| **Accounts per User** | Avg number of linked + manual accounts | 4+ |
| **Reminder Engagement Rate** | % of reminder notifications that result in user opening the app | >30% |
| **OCR Confirmation Rate** | % of OCR extractions where user confirms without editing any field | Baseline in v1; target 70%+ in v2 |
| **Free-to-Paid Conversion** | % of free users who upgrade within 90 days | Baseline in v1; target defined post-launch |
| **Feature Adoption — Reminders** | % of users with at least one active reminder set | >60% within 30 days |
| **Feature Adoption — Document OCR** | % of paid users who upload at least one financial document | >40% within 60 days |
| **Consent Renewal Rate** | % of users who renew account access consent before it expires | >80% |
| **Aggregated Stats Coverage** | % of linked accounts served via aggregated statistics endpoints (vs. raw transaction fallback) | Baseline in v1; maximise in v2 |

---

## 15. Risk Assessment & Mitigation

| Risk | Impact | Mitigation |
|------|--------|------------|
| **Data Breach** | Critical | Regular third-party penetration testing; AES-256 encryption at rest with LifeLedger-managed keys; TLS 1.2+ in transit; zero-knowledge architecture for credentials |
| **Account Access API Instability** | High | Graceful degradation to last known data; clear user-facing status indicators; no alerts triggered during known outages |
| **OCR Accuracy Failures** | High | Mandatory user confirmation before any OCR data is saved; manual entry always available as fallback |
| **GDPR / CCPA Non-Compliance** | Critical | Legal review of consent flows before launch; data minimisation enforced at schema level; erasure automation tested by QA |
| **Low Adoption** | High | Freemium model lowers barrier to entry; referral program targeting the Busy Couple demographic to drive household sharing adoption |
| **Consent Expiry Churn** | Medium | 7-day pre-expiry reminders; one-tap renewal flow; frictionless re-authentication UX |
| **Government Vehicle API Unavailability** | Low | Fallback to manual date entry; no reminders triggered until user confirms date |
| **Aggregator Commercial Risk** | Medium | Dual aggregator strategy (Plaid primary, Salt Edge secondary) reduces single-vendor lock-in |
| **Freemium Conversion Failure** | Medium | Monitor conversion funnel from launch; adjust upgrade triggers in first 60 days if conversion is below threshold |
| **Raw Transaction Privacy Exposure** | High | Aggregated statistics endpoints preferred; server-side-only categorisation where raw access required; no transaction data forwarded to third-party analytics |
| **Key Management Failure** | Critical | LifeLedger-owned key management with automated rotation; BYOK option for advanced users provides an additional audit layer |
