# CREVA

**CREVA** stands for **Crowdsourced Risk Evaluation & Vendor Authentication**

> _"The Truecaller for Payments"_ — A Crowdsourced Fraud Intelligence & Secure Payment Infrastructure for Africa.

**Hackathon Target:** Enyata x Interswitch Buildathon
**Category:** Payment (P) + Emerging Technology (AI/OCR)

---

## 🧭 Executive Summary

Digital payment fraud and social commerce scams cost Nigerians millions daily. CREVA bridges the gap between community awareness and technical fraud prevention.

Operating on a hybrid **B2B/B2C model**, CREVA acts as a _Truecaller for Payments_. It provides:
- An **enterprise API** for fintechs to block fraudulent transfers in real-time.
- A **standalone consumer app** to verify vendors and execute secure, scam-free payments powered by Interswitch.

---

## 🏛️ Platform Architecture — The Three Pillars

### Pillar 1: B2B Enterprise API _(Core Revenue Engine)_
Partner banks and fintech apps call the `/verify-risk` endpoint before processing outward transfers. Partners both **consume and push** flagged accounts into the CREVA network, creating a continuously updating, ecosystem-wide fraud database.

### Pillar 2: B2C Community Engine _(Data Collection)_
Victims upload screenshots of scam chats or receipts. CREVA uses **AI OCR** to automatically extract NUBANs and phone numbers. Entity resolution links NUBANs, Interswitch-verified account names, and metadata (e.g., WhatsApp numbers). If scammers reuse identifiers, new accounts are proactively flagged.

### Pillar 3: Embedded Safe Pay _(The Interswitch Bridge)_
If a vendor is marked **Safe**, users can proceed to pay securely inside the app. CREVA generates a **dynamic Interswitch virtual account** displaying `CREVA - Vendor Name` as a visual trust anchor. Once payment is received, funds are instantly disbursed to the vendor's actual account.

---

## 🔌 Interswitch API Integrations

| API | Purpose |
|---|---|
| **Name Enquiry API** | Validates NUBANs and fetches true account names for entity linking |
| **Pay with Transfer API** | Generates dynamic virtual accounts on NIBSS Instant Payment rails |
| **Transfers API** | Disburses funds instantly to vendor accounts after successful collection |

---

## 💰 Business Model & Unit Economics

- **B2C Buyer Protection Fee:** Buyers pay a small flat fee at checkout — covers API costs and generates revenue while vendors receive their exact asking price.
- **B2B Enterprise Licensing:** Fintechs pay a micro-fee per `/verify-risk` API call during their transaction flow.

---

## 🛠️ Technical Stack

| Layer | Technology |
|---|---|
| Backend | FastAPI (Python) |
| Database | PostgreSQL |
| Frontend | Next.js |

---

## 🗃️ Database Schema (Planned)

- `Users` — Registered consumers and vendors
- `Reports` — Community-submitted fraud reports
- `Flagged_Entities` — Resolved NUBANs, phone numbers, and linked identifiers
- `Transactions` — Safe Pay checkout and disbursement records

---

## 🗺️ API Endpoints (Planned)

- `POST /verify-risk` — B2B risk check endpoint for partner fintechs
- `POST /report` — Submit a scam screenshot for OCR extraction
- `POST /safe-pay/initiate` — Generate a dynamic Interswitch virtual account
- `GET /vendor/:id` — Fetch vendor trust score and history

---

## 🎯 Demo Day Pitch Flow

1. **Block** — Show a transfer attempt blocked with `403 BLOCK: High Fraud Risk`
2. **Report** — Demonstrate OCR extraction and Name Enquiry verification from a WhatsApp screenshot
3. **Pay** — Show Safe Pay checkout with Buyer Protection Fee breakdown and dynamic virtual account name display (`CREVA - Vendor Name`)

---

## 📋 Next Steps

- [ ] Design PostgreSQL database schema (Users, Reports, Flagged_Entities, Transactions)
- [ ] Map FastAPI endpoints for OCR extraction and Interswitch OAuth flows
- [ ] Wireframe Next.js UI for Check, Report, and Pay screens

---

> Built for the **Enyata x Interswitch Buildathon** 🚀
