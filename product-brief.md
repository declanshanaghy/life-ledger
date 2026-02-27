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
7. [Reminder Engine](#7-reminder-engine)
8. [Insurance Document Handling](#8-insurance-document-handling)
9. [Joint Accounts & Shared View](#9-joint-accounts--shared-view)
10. [Freemium Model](#10-freemium-model)
11. [Regulatory & Compliance](#11-regulatory--compliance)
12. [Out-of-Scope — v1](#12-out-of-scope--v1)
13. [Success Metrics](#13-success-metrics--analytics)
14. [Risk Assessment](#14-risk-assessment--mitigation)

---

## 1. Executive Summary

### Vision

LifeLedger is a comprehensive financial command center designed to consolidate investments, insurances, and daily cash flow into a single automated dashboard, empowering families and individuals with proactive financial health guidance.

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
| Launch Geography | UK-first. EU and US expansion in subsequent releases. All product decisions must be compatible with a UK-first scope. |

---

## 2. Problem Statement & Opportunity

### The Problem: Financial Fragmentation

Managing personal net worth today requires jumping between **5–10 separate apps** — banking, brokerage, car loans, insurance. This fragmentation causes:

| Symptom | Impact |
|---------|--------|
| **Hidden Costs** | Missing insurance renewals or car tax deadlines leads to fines |
| **Inefficiency** | No holistic view of incomings vs. outgoings across platforms |
| **Stagnant Assets** | Idle cash sits uninvested rather than redirected to high-yield options |

### The Opportunity

With the rise of Open Banking and AI, there is a significant competitive gap for a **Life Management** tool that doesn't just track data — it anticipates needs:

> *"Your car tax is due in 14 days. Your current cash balance can cover this."*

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
| **Consolidation** | As a user, I want to link all my financial accounts via Open Banking so that I can see my true net worth in one place. |
| **Proactive Alerts** | As a car owner, I want to be alerted when my tax or insurance is expiring so that I avoid fines. |
| **Smart Allocation** | As an investor, I want AI-driven suggestions on where to put surplus cash so that my money works harder. |
| **Shared View** | As one half of a couple, I want to share a household view with my partner while keeping my personal accounts private. |
| **Manual Override** | As a user, I want to manually enter dates and amounts when automated data is unavailable so that my ledger is always complete. |

---

## 4. Functional Requirements (MoSCoW)

### Must Have

| Feature | Description |
|---------|-------------|
| **Secure Account Linking** | Connection to UK banks and brokers via Salt Edge (Open Banking). Plaid included as secondary aggregator for users with US-held accounts. |
| **Automated Ledger** | Categorised view of income vs. expenses, updated on each sync cycle |
| **Net Worth Dashboard** | Single-screen snapshot of total assets and liabilities across all linked accounts |
| **Reminder Engine** | Push and email notifications for vehicle tax, MOT, and insurance policy renewals |
| **Manual Entry** | User can manually add any account, balance, date, or document that cannot be automated |
| **GDPR Consent Flows** | Explicit consent capture at account creation; data deletion on request within 30 days |
| **Encryption at Rest and in Transit** | AES-256 encryption for all stored user data; TLS 1.2+ for all data in transit |

### Should Have

| Feature | Description |
|---------|-------------|
| **Insurance Document OCR** | Scan or photograph physical and digital insurance documents to extract policy number, provider, and expiry date. Manual correction flow required for every OCR result. |
| **Joint Accounts / Shared View** | Invitation-based household view allowing partners to share selected accounts and goals |
| **AI Financial Insights** | Plain-language summaries of spending patterns and surplus cash opportunities |
| **Re-authentication Prompts** | Clear in-app prompts when Open Banking consent windows expire, with one-tap renewal |

### Could Have

| Feature | Description |
|---------|-------------|
| **Brokerage Integration** | Read-only connection to investment platforms (Hargreaves Lansdown, Freetrade, Trading 212) for portfolio visibility |
| **Subscription Tracker** | Auto-detected recurring charges with one-tap cancellation guidance |
| **Savings Goal Tracker** | Named savings pots mapped to real accounts with progress visualisation |

### Won't Have (v1)

| Feature | Rationale |
|---------|-----------|
| **Payment Initiation** | Requires PIS licence; out of scope until v2 |
| **Tax Return Filing** | Specialist regulated territory; deferred |
| **Crypto Wallet Linking** | API landscape fragmented and compliance risk high; deferred |
| **Pension / SIPP Aggregation** | Separate pension aggregator APIs needed; deferred |
| **US or EU Market Features** | UK-first scope; regional expansion post-launch |
| **In-App Chat / Support** | Human support is out of scope; FAQ and email support only |

---

## 5. Onboarding & Account Linking

### Regional Scope and API Availability

| Region | Status | Aggregator |
|--------|--------|------------|
| United Kingdom | Supported at launch — broad bank coverage via Open Banking mandate | Salt Edge (primary) |
| Republic of Ireland | Partial — major banks covered, credit unions not yet available | Salt Edge |
| European Union | Deferred to v2. PSD2 coverage exists but requires per-country consent UX variation | Salt Edge (v2) |
| United States | Deferred to v2. Plaid provides strong coverage but requires separate compliance work | Plaid (v2) |

Coverage gaps are a known constraint: not every bank will be connectable at launch. Users must always be able to add accounts manually as a fallback.

### The Account Linking User Experience

The OAuth / Open Banking consent flow is a multi-step process that the product must design around, not hide from users. The realistic steps are:

| Step | What Happens | User Experience Requirement |
|------|-------------|------------------------------|
| 1. Select institution | User searches and selects their bank from a list | The list must show only banks confirmed as available in the user's region |
| 2. Redirect to bank | User is sent to their bank's own login screen | LifeLedger must clearly tell users they are leaving the app and going to their bank |
| 3. Bank authentication | User logs in and explicitly approves sharing specific data | The permission screen is controlled by the bank, not by LifeLedger |
| 4. Return and confirmation | User is returned to LifeLedger with the connection confirmed | LifeLedger must confirm which accounts and data types were successfully connected |
| 5. Re-authentication | UK Open Banking consent windows are 90 days maximum | The app must notify users 7 days before expiry and make renewal a single tap |

### Onboarding Flow Requirements

| Requirement | Detail |
|-------------|--------|
| **Minimum viable onboarding** | A user must be able to complete onboarding with zero linked accounts (manual-only mode) |
| **Progressive linking** | Accounts can be added at any time, not only during initial setup |
| **Failure handling** | If a bank connection fails or is declined, the user receives a clear explanation and is offered the manual entry path |
| **No third-party credential storage** | LifeLedger never stores the user's bank username or password. All authentication is handled by the bank via OAuth |
| **Connection status** | Dashboard must show the last-synced timestamp and connection health for every linked account |

---

## 6. Data Freshness & Sync Contract

### What the Product Promises Users

LifeLedger is a **read-only view** of financial data, not a real-time payment system. Data freshness must be communicated honestly to users at all times.

| Data Type | Realistic Refresh Cadence | User-Facing Promise |
|-----------|--------------------------|---------------------|
| Current account balance | Up to 4–12 hours, depending on the bank | "Updated within the last 12 hours" |
| Transaction history | Up to 24 hours | "Transactions from the last 24 hours may not appear" |
| Investment portfolio value | Daily close price for most providers | "Reflects yesterday's closing prices" |
| Insurance / vehicle dates | User-entered or OCR-extracted; static until changed | "Last updated [date]" shown on each entry |

### Stale Feed Behaviour

| Scenario | Product Behaviour |
|----------|-------------------|
| Bank connection healthy | Show balance with last-sync timestamp |
| Feed stale (>24 hours, connection still active) | Show last known balance with a visible stale indicator. Do not hide or zero out the balance. |
| Connection broken (consent expired or revoked) | Show a prominent reconnect prompt. Display last known balance labelled "Last known — reconnect to update." |
| Bank API unavailable (outage) | Show last known balance with an outage notice. No alerts or net worth changes triggered during an outage. |

### Manual Override

When automated data is unavailable or incorrect, users can manually override any balance or date. Manual values are visually distinguished from automated values (e.g. "Manually entered — [date]").

---

## 7. Reminder Engine

### What Events the Reminder Engine Covers

| Event Type | Source of Date | Data Entry Method |
|------------|---------------|-------------------|
| Vehicle tax (VED) renewal | UK DVLA public API (lookup by registration number) | Automated — user enters reg number; system fetches due date |
| MOT expiry | UK DVLA public API (lookup by registration number) | Automated — user enters reg number; system fetches due date |
| Car insurance renewal | OCR extraction from policy document, or manual entry | Semi-automated with mandatory manual confirmation |
| Home insurance renewal | OCR extraction or manual entry | Semi-automated with mandatory manual confirmation |
| Life / income protection renewal | Manual entry only | Manual — no reliable automated source in v1 |
| Subscription renewals | Auto-detected from transaction history | Automated — surfaced as suggestion; user confirms |

### DVLA API Availability

The DVLA provides a public Vehicle Enquiry Service (VES) API that returns MOT expiry and vehicle tax due dates for any UK-registered vehicle. This is free to access with an API key, covers all UK-registered vehicles, and is the primary automated data source for the Reminder Engine. This removes the dependency on user memory for these dates.

Key constraints:
- The DVLA API covers UK-registered vehicles only. Non-UK vehicles require manual entry.
- The API returns the due date; it does not send proactive notifications. LifeLedger's own scheduler drives all notification timing.
- Northern Ireland vehicles are included in the DVLA VES API.

### Reminder Notification Rules

| Rule | Detail |
|------|--------|
| **Default lead times** | 30 days, 14 days, and 7 days before any expiry date |
| **User control** | Users can customise lead times and mute any reminder |
| **Notification channels** | Push notification (primary) + email (secondary). SMS is out of scope for v1. |
| **Missed renewal** | If a due date passes without user action, a "This may have expired" alert is shown in-dashboard |
| **No advice** | The Reminder Engine does not recommend providers or products. It only informs. |

---

## 8. Insurance Document Handling

### Priority Reassessment

OCR of insurance documents is listed as "Should Have" in the MoSCoW table. However, without it, the Reminder Engine can only cover vehicle tax and MOT automatically. Insurance renewal alerts — which are a core user value proposition — depend on OCR or manual entry being reliable.

The decision: **OCR is elevated to a core workflow, but it must always be paired with a mandatory user-confirmation step.** The product never acts on an OCR-extracted date without the user reviewing and confirming it. This removes the risk of incorrect reminders caused by OCR errors, while still saving users the effort of typing out policy details.

### Insurance Document OCR User Flow

| Step | What Happens | Product Requirement |
|------|-------------|---------------------|
| 1. User uploads or photographs document | PDF upload or in-app camera capture | Both PDF and image (JPEG/PNG) accepted |
| 2. OCR extraction | System attempts to extract: provider name, policy number, cover type, start date, expiry date | Partial extraction is acceptable; blank fields presented to user for manual completion |
| 3. Confirmation screen | User reviews all extracted fields before saving | Every field is editable. No field is saved without user seeing it. |
| 4. Saved record | Data stored against the user's policy record | Displayed as "Confirmed [date]" to show user reviewed it |

### OCR Failure Handling

| Scenario | Product Behaviour |
|----------|-------------------|
| Document unclear or low quality | Show a prompt to retake or upload a clearer version. Offer to proceed with manual entry. |
| OCR cannot extract expiry date | All other fields shown; user fills in expiry date manually. |
| Handwritten documents | Flag as "may be inaccurate" and route directly to manual confirmation flow. |

### Document Storage

Uploaded policy documents are stored encrypted and associated with the user's account. Users can delete individual documents at any time. Document storage is a paid-tier feature (see Freemium Model).

---

## 9. Joint Accounts & Shared View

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
| Transaction history | If user enables sharing for that account | |
| Net worth total | Optional — user chooses whether to include private accounts in household net worth | |
| Personal documents (insurance, etc.) | Only if user explicitly shares | |
| Login credentials / bank passwords | Never | Always private |
| Personal profile (email, phone, DOB) | Never | Always private |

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

## 10. Freemium Model

### Principle

The free tier must be genuinely useful. The upgrade trigger is value realised, not feature withholding at the point of frustration.

### Free Tier

| Feature | Free Tier |
|---------|-----------|
| Linked bank accounts | Up to 2 |
| Manual accounts | Unlimited |
| Net worth dashboard | Included |
| Automated Ledger (transaction view) | Included |
| Reminder Engine (vehicle tax, MOT) | Included |
| Insurance reminders (manual entry only) | Included |
| Push and email notifications | Included |
| GDPR data export | Included |

### Paid Tier (LifeLedger Plus)

| Feature | Paid Tier Only | Rationale |
|---------|---------------|-----------|
| Linked bank accounts | Unlimited (vs. 2 on free) | Each connection has aggregator API cost |
| Insurance Document OCR | Paid | LLM/OCR processing cost per document |
| AI Financial Insights | Paid | LLM API cost per query |
| Document storage (policy documents) | Paid | Storage cost; high security overhead |
| Joint / Shared Household View | Paid | Adds complexity and support cost |
| Brokerage / investment account linking | Paid | Specialist aggregator cost |
| Data export (full history) | Paid | Storage and compute cost |

### Upgrade Trigger Points

The product surfaces upgrade prompts at natural friction points, not by blocking core tasks:

| Trigger | Prompt |
|---------|--------|
| User attempts to link a 3rd bank account | "You've reached the free limit. Upgrade to link unlimited accounts." |
| User attempts to upload an insurance document | "Document scanning is a Plus feature. Upgrade or enter details manually." |
| User views AI Insights teaser | "Unlock personalised financial insights with LifeLedger Plus." |

---

## 11. Regulatory & Compliance

### GDPR

| Requirement | Product Behaviour |
|-------------|-------------------|
| **Lawful basis** | Consent is the lawful basis for all data processing. Users explicitly consent at registration. |
| **Consent record** | The date, version of terms, and IP address of consent is stored for every user. |
| **Right of access** | Users can download all their data (profile, accounts, transactions, documents) from the app within 30 days of request. This is included in the free tier. |
| **Right to erasure** | On account deletion, all personal data is purged within 30 days. Aggregated, anonymised analytics data that cannot be re-identified is exempt. |
| **Data minimisation** | LifeLedger stores only what is necessary. Full transaction history is stored for up to 13 months (one full financial year plus one month). Older transactions are deleted unless the user has paid tier storage. |
| **Data residency** | All UK user data is stored on UK or EEA-based infrastructure. No user data is routed through US-based services without explicit consent and Standard Contractual Clauses in place. |

### Open Banking Authorisation Windows

| Constraint | Detail |
|-----------|--------|
| **90-day consent window** | Under UK Open Banking rules, user consent for account data access expires every 90 days. LifeLedger must re-request consent within this window. |
| **7-day pre-expiry alert** | Users receive an in-app notification and email 7 days before a consent window expires. |
| **Expired consent behaviour** | When consent expires, data sync stops. The last known balance is displayed with a clear label and a one-tap "Renew access" button. |
| **User-initiated revocation** | Users can revoke Open Banking consent at any time from within the app or directly via their bank. LifeLedger must support this and immediately stop syncing revoked accounts. |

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
| Transaction history | 13 months on free tier; unlimited on paid tier |
| Policy documents (uploaded) | Duration of account; deleted on account closure |
| Notification logs | 12 months |
| Consent records | 7 years (legal obligation) |
| Account access logs | 2 years |

---

## 12. Out-of-Scope — v1

The following are explicitly deferred. These are not oversights — they are deliberate scope boundaries to protect the 6-month delivery target.

| Item | Reason for Deferral |
|------|---------------------|
| **Payment Initiation (PIS)** | Requires separate FCA authorisation. Deferred to v2. |
| **US and EU market features** | UK-first launch. Regional UX variation, compliance, and aggregator contracts deferred. |
| **Pension and SIPP aggregation** | Pension aggregator APIs (e.g. Origo) require separate commercial contracts. Deferred. |
| **Crypto wallet linking** | Compliance landscape too volatile in v1 timeframe. Deferred. |
| **Tax return preparation or filing** | Requires HMRC authorisation. Out of scope. |
| **In-app messaging or live support** | Email support only in v1. |
| **More than 2 household members** | Complexity of multi-party consent and access control deferred. |
| **Shared household goals** | Joint savings goals require payment rails. Deferred. |
| **Business / company accounts** | Personal accounts only in v1. |
| **SMS notifications** | Push and email sufficient for v1. SMS cost and opt-in compliance deferred. |
| **Shared household goals** | Requires payment initiation to be meaningful. Deferred to v2. |
| **Third-party data selling or enrichment** | Not part of the business model. Explicitly out of scope. |

---

## 13. Success Metrics & Analytics

| Metric | Description | Target |
|--------|-------------|--------|
| **Monthly Active Users (MAU)** | Primary growth KPI | — |
| **Day-30 Retention** | Users still active 30 days after registration | 40% |
| **Accounts per User** | Avg number of linked + manual accounts | 4+ |
| **Reminder Engagement Rate** | % of reminder notifications that result in user opening the app | >30% |
| **OCR Confirmation Rate** | % of OCR extractions where user confirms without editing any field | Baseline in v1; target 70%+ in v2 |
| **Free-to-Paid Conversion** | % of free users who upgrade within 90 days | Baseline in v1; target defined post-launch |
| **Feature Adoption — Reminders** | % of users with at least one active reminder set | >60% within 30 days |
| **Feature Adoption — OCR** | % of paid users who upload at least one insurance document | >40% within 60 days |
| **Consent Renewal Rate** | % of users who renew Open Banking consent before it expires | >80% |

---

## 14. Risk Assessment & Mitigation

| Risk | Impact | Mitigation |
|------|--------|------------|
| **Data Breach** | Critical | Regular third-party penetration testing; encryption at rest and in transit; zero-knowledge architecture for credentials |
| **Open Banking API Instability** | High | Graceful degradation to last known data; clear user-facing status indicators; no alerts triggered during known outages |
| **OCR Accuracy Failures** | High | Mandatory user confirmation before any OCR data is saved; manual entry always available as fallback |
| **GDPR Non-Compliance** | Critical | Legal review of consent flows before launch; data minimisation enforced at schema level; erasure automation tested by QA |
| **Low Adoption** | High | Freemium model lowers barrier to entry; referral program targeting the Busy Couple demographic to drive household sharing adoption |
| **90-Day Consent Expiry Churn** | Medium | 7-day pre-expiry reminders; one-tap renewal flow; frictionless re-authentication UX |
| **DVLA API Unavailability** | Low | Fallback to manual date entry; no reminders triggered until user confirms date |
| **Aggregator Commercial Risk** | Medium | Dual aggregator strategy (Salt Edge primary, Plaid secondary) reduces single-vendor lock-in |
| **Freemium Conversion Failure** | Medium | Monitor conversion funnel from launch; adjust upgrade triggers in first 60 days if conversion is below threshold |
