# Coprsetr

**Compliance guides, policy templates and a trust center for companies that have to prove their security to buyers and auditors.**

[Live site](https://coprsetr.com) · Built and run by [Mark DeLeap King](https://markdeleapking.com)

![Coprsetr home page](screenshots/desktop.png)

## The problem

A bigger customer asks whether you have SOC 2. A regulator asks about HIPAA or GDPR. Small companies then lose weeks working out which rules apply, what an assessor wants on day one, and which documents to write. The answers are scattered across authority websites and consultants' slide decks. Once the work is done, the proof still has to reach the buyer, usually through a long security questionnaire and a pile of emails.

## What I built

- **A source-linked guide library.** Roadmaps for audits, privacy laws, security frameworks, authorizations and professional credentials, browsable by country and topic. Each step says who does what and what to hand over, and each guide links to the official rule it comes from.
- **Templates for every deliverable.** Editable worksheets with worked examples, plus a finder that turns a few questions about where you sell and what data you hold into a short roadmap.
- **Readiness checks** for SOC 2, ISO 27001, HIPAA, GDPR and PCI DSS. About ten minutes of plain questions gives a score and a sorted list of gaps. No account needed, and nothing is sent to the server.
- **A policy pack.** The policies an auditor asks for, filled in with the company's own details, mapped to the controls they cover, and downloadable as a zip. Team sign-offs are tracked with dates and exported as a CSV for the auditor.
- **A trust center.** One public page per company with standards and their status, security practices, subprocessors and a security contact. On Pro, private documents sit behind an NDA with access requests the owner approves, time-limited links and a download log.
- **A program workspace.** Recurring controls with due dates and evidence files, a vendor register, a risk register with a heat map, a questionnaire answer bank, and a compliance overview with a weekly summary email.
- **An auditor portal.** A read-only link for the auditor, or the whole audit packet as one ZIP.
- **Free tools.** A domain security check (HTTPS, security headers, SPF, DMARC, security.txt) and generators for DMARC, SPF, security.txt and Content-Security-Policy.

## Architecture

```mermaid
flowchart LR
  V[Visitor] --> CF[Cloudflare<br/>edge cache, WAF, Turnstile]
  CF --> W[Next.js app]
  W --> G[Guide catalog<br/>read-only DB role]
  W --> A[(Postgres<br/>accounts and workspace)]
  W --> S[Stripe billing]
  W --> L[LLM picks guides<br/>validated against catalog]
  X[Hourly collector] --> P[(Public data snapshots<br/>FedRAMP, openFDA, CISA)]
  P --> W
  T[10 minute job timer] --> W
```

## Engineering highlights

- **A domain check that cannot be turned on its own network.** Every hostname and every redirect target is resolved with a DNS lookup and refused if any address is private or reserved. The request then connects to that vetted address, so nothing resolves twice. Ports are limited to 80 and 443, redirects to four hops, each request to 5 seconds, the whole check to 8 seconds, and no response body is read past 64 KB.
- **Rules decide, language models only suggest.** The guide finder asks a large language model to pick up to three guides, then checks every pick against the real catalog and drops anything that is not in it. The model never sees account data. The questionnaire matcher is plain code (whole-word tokens, stemming, synonyms, IDF weights) and says "no match" below its threshold, so the member answers by hand rather than getting a wrong answer.
- **Auditor links are stored as hashes.** The portal token is looked up by its hash and compared again in constant time. Each invite is protected by an emailed code, can be revoked at once, and rotating the link invalidates the old one and its cookies.
- **Signed one-click unsubscribe.** Update emails carry HMAC-signed links and a List-Unsubscribe header. Confirmation tokens are random and stored only as a hash.
- **Public pages at the edge, private pages never.** Public pages get cache headers only when there is no session cookie and the request is not an app data request. A test simulates those header rules. Account, sign-in and billing pages stay private.
- **Careful account handling.** Passwords use scrypt. Closing an account needs an emailed code, and it refuses to delete if the paid subscription cannot be cancelled. Trial abuse is limited with an HMAC of the card fingerprint, not the card itself.
- **Public data with fallback.** An hourly collector refreshes FedRAMP, openFDA and CISA snapshots independently. If a source fails or returns older data, the last good snapshot stays up, and the page shows both the source date and the last successful check. The web role can only read the snapshot table.
- **Content safety.** Trust center text and logos are screened, and a held page is hidden until it clears.
- **Tested logic.** The rules for the domain check, trust pages, policies, risks, vendors, controls, billing tiers and trials are pure functions with their own test files.

## Stack

Next.js (App Router) · React · TypeScript · Postgres · Stripe Billing · Cloudflare (edge cache, WAF, Turnstile) · systemd timers for background jobs · Node test runner

## Screens

<p>
  <img src="screenshots/mobile.png" alt="Coprsetr on a phone" width="300">
</p>

---

<sub>The product source is private. This repository documents the product and the engineering decisions behind it. © 2026 [CloudVerg](https://cloudverg.com/) LLC. All rights reserved.</sub>
