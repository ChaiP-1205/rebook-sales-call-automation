# Rebook: sales call follow-up automation

**Never lose a deal to a missed demo or a quiet week.**

After a demo, two things quietly kill deals: the prospect who never showed, and the one who liked it and then went silent. Rebook catches both and writes the follow-up, so all that is left for you is to read it and press send.

**At a glance**
- **Catches no-shows** from your calendar and call notes, every hour
- **Resurfaces quiet contacts** by days since the last call, every day
- **Drafts the follow-up** in Gmail with Gemini. You review and send
- **Keeps HubSpot current**, with no duplicate drafts on reruns

## Why it exists

Follow-up is the first thing to slip when the calendar is full. A no-show gets no reply, and a promising contact drifts for two weeks before anyone remembers. Nobody skips it on purpose. It just never gets a slot.

Rebook gives it one. It watches the two moments where follow-up matters most and puts a draft in front of you the same day.

## What you get

**No-show follow-up (runs hourly).** A call with no notes after it ended counts as a no-show. Rebook flags the contact in HubSpot and drafts a short, warm reschedule email.

![Rebook A canvas](screenshots/rebook-a-canvas.png)

**Contact resurfacing (runs daily).** Contacts are tiered by days since the last call: Active, Needs resurface, Urgent. When a tier changes, Rebook drafts a re-engagement email.

![Rebook B canvas](screenshots/rebook-b-canvas.png)

![HubSpot contacts after a run](screenshots/hubspot-tiers.png)

- **You stay in control.** Gmail drafts only. A person sends every email.
- **No duplicate drafts.** HubSpot holds the flag and the tier, so a rerun skips anyone already handled.
- **Easy to tune.** The tier thresholds sit in one Code node.

## Who it's for

Founders and small sales teams who run their own demos and have nobody chasing follow-up.

## Try it

The three workflows are in `workflows/`. Bring your own Gemini, HubSpot and Google credentials, replace the `YOUR_...` placeholders, and run them in order: reset and reseed, then A, then B.

## Good to know

- **Call notes come from a Google Sheet** standing in for a note-taker. The demo contacts are made up.
- **No notes means no-show**, not confirmed absence. Tier thresholds are fixed numbers.

## Built with

n8n, Google Calendar, Google Sheets, Gmail, HubSpot, Gemini.

---

Built by [Chaitrali Patne](https://github.com/ChaiP-1205), GTM engineer.
