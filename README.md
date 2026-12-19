# Road to FIFO Sparky ⚡

Personal goal tracker for a student in Perth, WA — Year 10 in 2027, aiming for a FIFO electrical apprenticeship after Year 12 (late 2029 / early 2030).

Single static page (`index.html`, no build step), hosted on Cloudflare Pages.

## What's in it

- **Starting profile card (editable):** school level, maths stream, McDonald's crew job, shift streak, Crew Trainer goal, shift manager reference status, asthma + annual GP Asthma Action Plan reminder.
- **Milestones by stage:** Year 10 (2027), Year 11 (2028), Year 12 (2029), Post-School & Site Tickets (18+). Every milestone can be ticked, edited, deleted, given a short note, and new ones added.
- **Hour trackers:** 150 pre-apprenticeship placement hours and 50 WA manual logbook hours (including night hours), each with a progress bar.
- **Tickets:** White Card, LVR + CPR (with annual expiry date tracker), Working at Heights, Confined Space Entry, plus the 4-year UEE30820 Cert III in Electrotechnology + WA Electrical Worker's Licence.
- **Countdown** to 1 July 2029 — Year 12 FIFO application season (Rio Tinto, BHP, Fortescue, EGT).
- **Top overall progress bar** that updates as milestones are ticked.

## Saving

Everything saves automatically to the browser's `localStorage` (key `fifo-sparky-v1`). **Export JSON** downloads a backup; **Import JSON** restores one. No account, no server, no data leaves the browser.

## Sources

Milestone notes marked "Handbook" come from Ursula Frayne's 2027 Year 7–9, Year 10 and Year 11–12 Curriculum Handbooks — including the 60%/65% maths cut-offs, the CET pre-apprenticeship being off-campus, and the Year 9 maths pathways (9M1 → Pre-Specialist, 9M2 → Pre-Methods). The handbook PDFs themselves are not in this repo.

Same standard theme as Luke's other sites: one light theme only, no dark mode. Still-water palette — `#c8edff` background, white cards, ink `#1c3850`, accent `#2c6e92`, gold thread, Georgia display headings.
