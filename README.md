# The Basement Verdict

![App preview](assets/preview.png)

![Vintage banner](assets/banner.jpg)

**Live:** https://thebullbrew.github.io/basement-verdict/
**Repo:** https://github.com/thebullbrew/basement-verdict

## What it does

Every unfinished basement is a contractor's favourite sales pitch. The Basement Verdict prices three roads honestly, in NPV over your hold:

- **Leave it unfinished** — the $0 baseline. Doing nothing is a real option, and it wins more often than salesmen admit.
- **Finish as living space** — finish cost per square foot, credited with what the room is honestly worth to you each month plus a resale value-added per square foot you set yourself (finished basements rarely return their full cost at resale, so that number is an input, not a promise).
- **Build a rental suite** — the heavier build (egress, bath, kitchenette priced separately), rent after vacancy, minus upkeep, insurance, utilities and expected water damage, plus its own resale credit.

Two gates override the spreadsheet:

- **DRY IT FIRST** — active water vetoes everything. Finishing over seepage is expensive mould food; waterproof, live through one wet season, then re-run the numbers.
- **CHECK THE HEADROOM** — if the suite pencils but the ceiling sits under the 7-foot line most codes require for legal living space, verify egress and ceiling rules before pricing in a tenant.

It also solves the **break-even suite rent**, both paybacks, a suite-rent sensitivity table, and lets you save cases and copy a plain-English summary. Four presets, including The Grandmother House and The Damp Ranch.

## The method

NPV = −upfront (finish cost + moisture mitigation, plus suite extras on the rental road) + annual net discounted over the hold + resale value added, discounted back from sale. Suite annual net = rent after vacancy − extra costs − expected water damage. Break-even rent is the smallest rent whose suite NPV clears $0, found by binary search.

## How to run

Open `docs/index.html` in any browser — it's a single self-contained page, works from `file://`, and installs as a PWA with offline support. No backend, no accounts, no tracking; saved cases live in your browser's localStorage only.

*Dark aesthetic: variation 9 — Smoked Oak (warm amber on smoked wood, rounded lamplit cards). Estimates only — check local code and get real quotes before you frame a single wall.*
