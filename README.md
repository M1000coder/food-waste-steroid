# 🥕 Food Waste Steroid

**Less food in the bin, more money kept.**

Built for home cooks, families and small kitchens: twelve calculators that answer in seconds, plus a local **Use-first list** board for the real follow-through — in one file, entirely in your browser, with no account and nothing uploaded.

![Food Waste Steroid](assets/hero.svg)

## Why it helps

Big platforms bury simple questions behind sign-ups and subscriptions. Here the number you need is one tap away, your inputs never leave your device, and the board remembers what you decided to do next.

## How it works (the proof)

Every tool shows its inputs with editable assumptions — factors, rates and prices are fields, not hidden constants — and recomputes live from standard formulas. Favourites, copyable summaries and JSON import/export are built in; the board persists in localStorage on this device only. The same formulas are exercised by automated tests (`node tests/test.js`), including that each result actually reacts when its first input changes.

## Try it in 60 seconds

Open `index.html`, or use the live page: https://m1000coder.github.io/food-waste-steroid/

Pick a tool, replace the example numbers with yours, read the result, then add one entry to the Use-first list board (for example: Yoghurt / expires tomorrow).

## The 12 tools

- **Waste share** (% of food bought) — fields: Wasted (kg/week), Bought (kg/week)
- **Money wasted** (€/month) — fields: Wasted (kg/month), Average price (€/kg)
- **Meals from leftovers** (meals) — fields: Leftovers (kg), Portion (kg)
- **CO2 from wasted food** (kg CO2/year) — fields: Wasted (kg/week), Factor (kg CO2/kg)
- **Stale bread cost** (€/month) — fields: Slices wasted per week, Price per slice (€)
- **Expiry risk value** (€ at risk) — fields: Items expiring soon, Average value (€)
- **Portion total needed** (g) — fields: People, Portion per person (g)
- **Shopping overbuy** (€ over plan) — fields: Actually spent (€), Planned (€)
- **Compost diverted** (kg/year) — fields: Composted (kg/week), Weeks
- **Freezer portions** (portions) — fields: Batch cooked (kg), Portion (kg)
- **Plate waste share** (%) — fields: Plate waste (kg), Food served (kg)
- **Saving if waste is cut** (€/month) — fields: Monthly waste cost (€), Cut (%)

## Honest limits

- Waste factors and prices are averages — weigh your bin for one week to replace guesses with your own data.
- Local-first means no shared multi-user sync, no payments and no automatic reminders; export JSON to back up or move your board.
- Nothing is uploaded: no tracking, works offline after first load. Avoid storing sensitive personal details in the board.

## Run the tests

```bash
node tests/test.js
```
