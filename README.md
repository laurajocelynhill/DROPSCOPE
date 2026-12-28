# DropScope

I've always been really into CSGO, and I've spent more money on crates, trading and the game than I'd like to admit.

So I made DropScope. It follows one skin: how you got it, what you spent, and what you actually ended up with.

**All activity and prices are invented.** LJHILL is my demo profile, and my Steam account is not accessed.

## What you can do
- Step through three items on an animated timeline
- See cost and estimated value as of any event
- Add your own fictional entries and watch the result change
- Try the odds explainer: 1 − (1 − p)ⁿ for at least one hit in n independent opens

## How it works
It is one HTML file with plain JavaScript, no framework and no build step.

- **An item is a list of events.** Totals are recalculated from that list rather than stored.
- **"Cost so far" reuses the same function** on only the events up to the one selected.
- **The timeline is generated.** Events are spaced along an elliptical arc, and an SVG path is revealed with `stroke-dashoffset`.
- **Added entries stay in `localStorage`.** Entries can't be backdated or added after a sale.

## Simplifications
- The Steam Market fee is modeled as price − price / 1.15, ignoring rounding and minimum fees.
- Money is stored as floating-point dollars. A real ledger should use integer cents.
- Unsold items assume a sale at the latest estimate on the Steam Market.
- There is no inventory import, live pricing or automated test suite.

## Run it
Open `index.html` in a browser. Images and fonts need an internet connection.

## Credits
Built with help from Claude (AI). Item images are Valve artwork from Steam's image host. Image links and item data come from [ByMykel/CSGO-API](https://github.com/ByMykel/CSGO-API). Not affiliated with Valve.
