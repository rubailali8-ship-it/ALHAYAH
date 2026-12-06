# OPD Growth System: your 4 AI employees

A client-acquisition pipeline that sells the **OPD Growth System** (website rebuild + local SEO + 3 months of
patient-acquisition campaigns) to **20–150 bed private hospitals in India**.

```
 HUNTER ──▶ AUDITOR ──▶ WRITER ──▶ CLOSER ──▶ you take a 25-min call ──▶ CLOSER sends proposal
 finds &     OPD Leak     4-touch      replies, booking,
 qualifies   Report +     email +      briefs, proposals,
 hospitals   ₹ lost       LinkedIn     follow-ups
```

| Employee | Skill (run in Claude Code) | What it produces |
|---|---|---|
| Lead Hunter | `/lead-hunter Patna 25` | 25 qualified hospitals, tiered S/M, priority-scored, in the pipeline |
| Auditor | `/auditor next 10` | One-page OPD Leak Report (HTML + PDF + screenshots) per hospital |
| Writer | `/writer` | Gmail drafts (E1 + due follow-ups) + LinkedIn messages to paste |
| Closer | `/closer check replies` · `/closer prep BR-PAT-004` · `/closer proposal BR-PAT-004` | Reply drafts, calendar slots, pre-call brief, proposal, weekly scoreboard |

All employees read **`playbook.md`** first: ICP, offer, pricing, voice, compliance. Change strategy there, once.

## Rules built in

- **Nothing is sent automatically.** Every email is a Gmail draft you approve.
- **No cold WhatsApp.** WhatsApp only after a prospect replies.
- **No patient-number promises, no "No.1 / best" claims** (medical advertising rules).
- Email 1 has **no links or attachments** (deliverability). The PDF report goes out after they reply.

## Before the first send (one-time setup)

1. **Buy a separate outreach domain** (e.g. a variant of your name) and set it up in Google Workspace with SPF, DKIM and DMARC.
   Warm it up for 2–3 weeks: start at 5–10 emails/day, rise to ~30/day. Never send cold email from your main domain.
2. Replace `[OUTREACH_DOMAIN]`, phone/WhatsApp, and `[BANK / UPI DETAILS]` placeholders in `playbook.md` and the closer skill.
3. Connect Gmail for the **outreach** account (so drafts land there), Google Calendar, and Google Sheets (via Zapier).
4. ✅ Pipeline Google Sheet created: "OPD Growth System — Pipeline" in your Drive (dropdowns, colour-coded stages,
   live Scoreboard tab, Guide tab). Connect Google Sheets in Zapier so the employees can write rows to it directly.

## Weekly rhythm (50 hospitals/week)

Mon Hunter → Tue Auditor → Wed Writer → daily Closer → Fri scoreboard. See `playbook.md` §8.
