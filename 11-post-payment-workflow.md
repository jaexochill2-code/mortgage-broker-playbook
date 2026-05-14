# 11. Post-Payment Workflow

## Automation Stack (Zero Monthly Cost at Launch)

| Trigger | Action | Tool |
|---|---|---|
| PayPal payment confirmed | Confirmation email + onboarding form link | PayPal IPN → Zapier → Gmail |
| Form submitted | Notify operator via WhatsApp | Tally → Zapier |
| Form submitted | Add client to tracking sheet | Tally → Google Sheets |
| 48hrs no form | Reminder email + WhatsApp | Zapier time delay |
| 5 days no kickoff booked | Personal WhatsApp from operator | Manual trigger |

**Stack:** Tally.so (free) + Zapier free tier + Google Sheets + Calendly free + Gmail

## The Onboarding Form — Complete Question Set

**Section 1 — Identity & Compliance**
1. Full legal name (as it appears on NMLS)
2. NMLS ID number
3. Brokerage / company name
4. Direct phone number (goes on every email sent)
5. Preferred reply-to email address

**Section 2 — Market**
6. Primary metro area to target (e.g., Phoenix, Dallas-Fort Worth, Miami-Dade)
7. Any specific zip codes or submarkets to prioritize?
8. Any zip codes to EXCLUDE?

**Section 3 — Value Props (Feeds Directly Into Copy)**
9. Fastest pre-approval turnaround? (Same day / 24hrs / 48hrs / Other)
10. Do you offer a closing timeline guarantee? (Yes — N days / No)
11. Loan program specialties? (Conventional / FHA / VA / Jumbo / Non-QM / Bank Statement / DSCR / DPA / USDA / Other)
12. What's one thing you do better than most LOs in your market? (Write in own words — goes into email copy)
13. Agent testimonials or existing relationships? (Yes — paste below / No)

**Section 4 — Copy Preference**
14. Which email angle resonates most? (Speed / Communication / Programs / Let us choose)
15. Anything you absolutely do NOT want in the emails? (Rate claims, specific lender names, etc.)

**Section 5 — Infrastructure**
16. Existing domain for sending? (Yes — domain: ___ / No — we'll set one up)
17. Preferred sending domain format if creating: ([firstname][lastname].com / [brokerage].co / Other)

**Final field:**
18. Book your 7-day kickoff call: [Calendly link — required]

## The 7-Day Build Timeline

| Day | Task |
|---|---|
| 1 | Review onboarding form. Purchase domain. Configure DNS (MX, DKIM, DMARC, SPF). |
| 1–2 | Assign pre-warmed inbox from inventory OR start warm-up on new domain |
| 2–3 | Apollo list pull for target metro, filtered to 6+ transactions/year |
| 3 | ZeroBounce verification — remove all invalid, catch-all, or risky addresses |
| 4–5 | Customize copy based on form answers. Build 3 variants with their value props. |
| 6 | Load sequence into sequencer. Confirm all variables (name, NMLS, phone) are correct. |
| 7 | **Kickoff call** |

## The Kickoff Call Agenda (15 Minutes)

**Minutes 1–2: Show the list**
Screen share. Pull up the spreadsheet.
> "2,247 verified real estate agents in the Dallas-Fort Worth metro. Filtered to 6+ transactions in the last 12 months. ZeroBounce verified. This is your list."

Let them scroll. Let the number sink in. Names. Agencies. KW, Compass, RE/MAX.

**Minutes 2–6: Walk the copy**
Read Angle A out loud. Ask:
> "Does this sound like you? Anything about your style that isn't captured here?"

Take their edits. They are now co-authors. Walking away means abandoning their own words going to 2,247 people.

**Minutes 6–10: Walk the sequence**
Show the 3-touch sequence in the dashboard. Day 1, Day 4, Day 9. Show what a reply notification looks like.
> "When an agent replies, you get a WhatsApp ping from me and an email notification. You take the call. That's your only job."

**Minutes 10–15: Set expectations + confirm go-live**
> "First batch of 200 emails goes out [date]. Replies typically start within 3–7 days. I'll send you a weekly reply rate update. Any questions before we launch?"

## Capacity at Scale

| Clients | Time/Week | Model |
|---|---|---|
| 1–20 | ~8 hrs | Solo, fully manageable |
| 20–40 | ~16 hrs | Solo, tight but doable |
| 40–100 | ~40 hrs | Hire VA for Apollo pulls + form review |
| 100+ | Scale team | Dedicated campaign manager per 30 clients |
