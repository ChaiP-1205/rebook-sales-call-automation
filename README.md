# Rebook: sales call automation

Follows up on missed and quiet sales calls. It only creates Gmail drafts. A person sends every email.

![Rebook A canvas](screenshots/rebook-a-canvas.png)

## Problem

After a demo, no-shows and quiet contacts get lost. Rebook catches both.

## How it works

**A, hourly.** Finds recent demo calls in Google Calendar. A call with no notes counts as a no-show. It flags the contact in HubSpot and drafts a follow-up with Gemini.

**B, daily.** Tiers contacts by days since the last call: Active, Needs resurface, Urgent. When the tier changes, it drafts a re-engagement email.

![Rebook B canvas](screenshots/rebook-b-canvas.png)

![HubSpot contacts after a run](screenshots/hubspot-tiers.png)

Design choices:
- A human sends everything. Drafts only.
- HubSpot holds the state, so reruns do not create duplicate drafts.
- Tier thresholds sit in one Code node.

## Stack

n8n, Google Calendar, Google Sheets, Gmail, HubSpot, Gemini.

## Real vs stand-in

Call notes come from a Google Sheet standing in for a note-taker. Demo contacts are made-up Gmail plus-addresses. The rest runs live.

## Files

- `workflows/` three n8n workflows: reset and reseed demo data, A, B
- `sample-test-data.csv` the demo contacts

## Run it

Bring your own credentials (Gemini, HubSpot, Google). Replace the `YOUR_...` placeholders, set up the HubSpot properties and the Sheet the nodes expect, then run 0, A, B.

## Limits and next steps

- Notes from a Sheet, not a real note-taker
- No notes means no-show, not confirmed absence
- Fixed tier thresholds
- Drafts do not know the call date
