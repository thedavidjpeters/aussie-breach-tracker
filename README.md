# aussie-breach-tracker

A single-page, self-contained infographic of the December 2026 wave of cyber breaches hitting Australian businesses and government agencies.

![Preview](preview.png)

## What's in it

- **Key numbers**: 56 breaches in the past 30 days and 149 being tracked (Ironsights), +50% reported matters (NSW Police Cybercrime Squad), 54 incidents publicly disclosed in December alone (OzBreach).
- **The big one**: Woolworths — 14,000,000 customers and members, shown as 140 dots (each = 100,000 people).
- **The damage board**: log-scale bar chart of records/customers/documents confirmed exposed across 10 organisations, colour-coded by unit type.
- **The roll call**: 32 cards for the headline names (Woolworths, Australia Post, Monash IVF, Bunnings, Origin Energy, David Jones, DoorDash, NAB, Legal Aid NSW, AGD, ACNC and more).
- **The long tail**: grouped chips for the smaller names and third-party dominoes (Yotpo, accesso, Triple Whale, Campaign Monitor, Bazaarvoice), with unverified extortion-group claims (2027 Dataleaks) clearly flagged.

## Notes on the data

- Figures are as reported on 16 December 2026; several totals were still under investigation.
- Mixed units: customers vs records vs documents are labelled per bar and in the legend; the bar chart uses a log scale (stated on the page).
- Origin Energy's ~900,000 is its August 2026 breach, labelled as such.
- The "54" December figure comes from the OzBreach register; the Guardian's running list counts "more than 30 businesses" plus multiple government agencies.
- Unverified claims are claims by an extortion group only, not confirmed by the organisations named.

## Sources

- news.com.au / NewsWire, “Hackers target NSW Legal Aid in dupe phone call…”, 15 Dec 2026
- The Guardian, live explainer, 16 Dec 2026
- OzBreach register (December 2026), 16 Dec 2026
- ABC News running coverage, 11–16 Dec 2026
- BreachHelp summary, 16 Dec 2026
- Company and government statements: ACNC, Attorney-General's Department, Monash IVF

## View

Open `index.html` in a browser — no build step, no dependencies (one Google Fonts link with system fallbacks). The page is complete without JavaScript; animation/count-up is a progressive enhancement.

Repo: https://github.com/thedavidjpeters/aussie-breach-tracker · Live page: https://thedavidjpeters.github.io/aussie-breach-tracker/ (turn on in Settings → Pages → Deploy from a branch → `main` → `/ (root)`).