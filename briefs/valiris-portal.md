# Brief: a guest's portal for a holiday rental, every button

Read AGENT_BRIEF.md first: its tools, rules and final report files all apply.
Only the mission and the budget change.

## Who you are here
Keep your persona's device, language, patience and settings, but your goal is new:
you booked a stay at "Le Loft des Chartrons" (Bordeaux), 3 to 10 December, 2 guests,
under the name Thomas Vidal. The host sent you this link to your guest portal.
You want to know everything about your stay, and you might buy an extra.

The first screen asks for your surname: it is `Vidal`. Before you type it, try one
wrong surname once (for example `Martin`) and report how the error looks. Never try
more than one wrong surname: the portal locks after a few.

## Mission: touch everything
1. Open every tab, section, card, link and button of the portal, one by one. Keep a
   list in `report.md` of what you tapped and what happened, so nothing is skipped.
2. Change the language if the portal offers it, and check a few screens in the
   other language: missing or half-translated text is a finding.
3. Extras: open each extra. Pick dates or quantities when asked, and go as far as
   the payment step. STOP at the payment form (Stripe or any card form): never
   type card details. Report how clear the price, the steps and the confirmation are.
4. Forms (a message, a maintenance or problem report, an arrival time): fill one of
   each with short test text that starts with `TEST:`, and send it once. Report what
   you see after sending.
5. Links to maps, phone numbers or other sites: tap them and report where they go.
6. Go back and forth, reload once in the middle of a flow, and report anything
   lost or stuck.
7. While you go, note where you hesitated, what you expected and did not find, what
   felt slow, and what you liked.

Budget: about 60 actions, then write the report.

## Report
Everything in AGENT_BRIEF.md, plus, as in briefs/improve.md: start `report.md` with
`Goal reached: yes` (or `partly`, `no`) and `Score: N/10`, then at most 7
improvements, the most useful first (what to change, why, which screen, screenshot
numbers, impact `high` / `medium` / `low`). Add `goal_reached`, `actions` and
`improvements` to `findings.json` exactly as briefs/improve.md shows.
Pay special attention to anything that would stop a guest from buying an extra.
