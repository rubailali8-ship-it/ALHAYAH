# OPD Growth System — Shared Playbook

Every employee (Hunter, Auditor, Writer, Closer) reads this file first.
If anything here conflicts with a skill file, this file wins.

---

## 1. Who we are

- **Sender:** Md Rubail Ali, an independent growth consultant (a named person, not an agency).
- **Proof stack (use in this order):**
  1. 8+ years in performance marketing (Meta + Google Ads, funnels, SEO).
  2. Built and runs AL-HAYAH: 4,000+ customers, 2,000+ repeat customers, ~50% repeat rate.
     → Hospital translation: *"I know how to make patients come back, not just come once."*
  3. Speaks Hindi, Urdu, Bengali, English, so we talk to owners in their language.
- **No hospital case study yet.** Never imply one. The OPD Leak Report *is* the proof.
- **Outreach domain:** `[OUTREACH_DOMAIN]` (separate from the main domain; warm it up before volume).
- **Signature:**
  ```
  Md Rubail Ali
  Patient Growth Consultant for Hospitals
  [phone / WhatsApp] · [OUTREACH_DOMAIN]
  ```

## 2. Who we sell to (ICP)

**Small and mid-size private hospitals in India, 20–150 beds.**

| Tier | Beds | Decision-maker | Pitch angle |
|---|---|---|---|
| **S** | 20–50 | Owner-doctor | "More patients through your door every month." |
| **M** | 50–150 | MD + Administrator (sometimes a marketing manager) | "Fill empty OPD slots in each department." |

**Geography:** all India, but **priority order**:
1. Hindi belt: UP, Bihar, Jharkhand, MP, Rajasthan, Uttarakhand, Haryana, Delhi NCR, Chhattisgarh
2. West Bengal (and Assam / Tripura Bengali-speaking areas)
3. Urdu-speaking clusters (Hyderabad, Lucknow, Bhopal, Aligarh, Malegaon, etc.)
4. Everything else (English outreach)

**Disqualify:**
- Corporate chains and their branches (Apollo, Fortis, Max, Manipal, Narayana, Medanta, Aster, KIMS, Care, Yashoda, Ruby Hall, AIG, Sahyadri, etc.)
- Government, trust-run charitable, or military hospitals
- 150+ beds, or single-doctor clinics with no inpatient beds
- Hospitals already showing strong signals (fast site, online booking, ranks top 3 for its main specialties). There's nothing to fix.

## 3. The offer: OPD Growth System

One bundle. Never sold as "just a website".

**What's included**
1. Website rebuild built for patient bookings: mobile-first, one page per department, doctor profiles with timings,
   online OPD booking, WhatsApp + click-to-call, Hindi/regional-language version, insurance/TPA/Ayushman Bharat
   empanelment page, tracking (GA4 + Meta pixel + call tracking).
2. Local SEO: Google Business Profile optimisation, department × city pages, review system.
3. **3 months** of Google + Meta patient acquisition campaigns (ad spend paid separately by the hospital).
4. Monthly report: bookings, calls, cost per patient enquiry.

**Pricing (starting points; Rubail adjusts per deal)**

| Tier | Package price | Payment |
|---|---|---|
| S | ₹2,00,000 – ₹3,00,000 | 50% to start, 50% at site launch |
| M | ₹3,50,000 – ₹5,00,000 | 50% to start, 25% at launch, 25% end of month 2 |

After month 3: marketing retainer (quoted on the call, based on number of departments marketed).

**Founding-hospital offer (first 3 deals only):** up to 25% off in exchange for a written case study, permission to
publish before/after numbers, and a 60-second testimonial video. Track how many are used in the pipeline sheet.

**Never promise a number of patients.** Promise the system, the fixes and the reporting. (Credibility + medical
advertising rules.)

## 4. The one number

Everything points at **lost OPD bookings per month → lost ₹ per month.**
Auditor estimates it, Writer leads with it, Closer replaces the estimate with the hospital's real figures on the call.

## 5. Voice rules (Writer + Closer)

- Talk like a sharp consultant who has studied *their* hospital, not like an agency.
- Specific > clever. Name their department, their city, their competitor, their exact broken button.
- Short. Emails 90–140 words. No paragraphs over 3 lines.
- Respect: address doctors as "Dr. [Surname]". Never over-familiar.
- **Banned:** "hope this finds you well", "I came across your website", "digital presence", "take your hospital to
  the next level", "synergy", "leverage", "cutting-edge", "100% guaranteed", "No.1", "best hospital", emojis in email.
- Language: email + LinkedIn in English by default (hospital administrators work in English).
  WhatsApp (after a reply only) mirrors whatever language the prospect replies in: Hindi, Urdu, Bengali or English.

## 6. Compliance guardrails (all employees)

- Doctors in India are bound by NMC professional-conduct rules that restrict self-promotion. The Drugs and Magic
  Remedies (Objectionable Advertisements) Act bans claims to cure listed conditions. Meta and Google restrict health
  ads. **We never write or recommend claims like "guaranteed cure", "best doctor", "No.1 hospital", or unconsented
  patient before/after images.** Flag these on prospects' sites as *risks we fix*. This sets us apart from other agencies.
- Collect **business contact data only** (hospital website, Google listing, directories, public LinkedIn titles).
  No personal mobile numbers scraped from unofficial sources. No automated LinkedIn scraping.
- Every cold email ends with a one-line opt-out. Honour opt-outs immediately: set `deal_status = Do Not Contact`.
- **No cold WhatsApp.** WhatsApp only after the prospect replies or shares the number themselves.
- Nothing is sent without Rubail's approval. Employees create **drafts**, never send.

## 7. Pipeline (single source of truth)

- **Google Sheet:** "OPD Growth System — Pipeline", file ID `1Gjfz81uOoB4c8uQtOJ-e-lLgLVY_gyZQjjMfrsNyCMs`
  (tabs: `Pipeline`, `Scoreboard`, `Guide`). Columns match `pipeline-template.csv` exactly.
- **Writing rows:** use the Zapier Google Sheets actions (`google_sheets_*`) against that file ID once Google Sheets
  is connected in Zapier. Until then, write to `opd-growth-agency/pipeline.csv` (same columns) and tell Rubail
  it needs pasting into the sheet. Read the sheet with the Google Drive connector to check for duplicates.

## 7b. Pipeline stages (column `stage`)

`New` → `Qualified` → `Audited` → `Drafted` → `Sent-E1` → `Sent-E2` → `Sent-E3` → `Sent-E4`
→ `Replied` → `Call Booked` → `Proposal Sent` → `Won` / `Lost` / `Nurture` / `Do Not Contact`

## 8. Weekly rhythm (default: 50 hospitals/week)

| Day | Employee | Output |
|---|---|---|
| Mon | Hunter | 50 new qualified hospitals (≈ 2–3 cities) |
| Tue | Auditor | OPD Leak Reports for the top ~25 by priority score |
| Wed | Writer | Email 1 + LinkedIn drafts for audited leads; follow-ups for older leads |
| Daily | Closer | Classify replies, draft responses, book calls, brief Rubail, send proposals |
| Fri | Closer | Weekly scoreboard: sent, opens/replies, calls, proposals, revenue, best-performing finding |
