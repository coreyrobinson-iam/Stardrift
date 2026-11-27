# Stardrift

A single-file HTML5 strategy game played from a ship's command terminal. You captain the *Rust Bucket*, a small freighter working the frontier between rival factions, with a crew of three and a salvaged ship AI called MERIDIAN.

Every credit you earn or spend runs through the causal ledger, the same economy the AI empires use. Frontier jumps cost fees, failed jumps keep the fee, and a ship that runs out of money mid-route can end up calling a tow.

**Play it:** https://coreyrobinson-iam.github.io/Stardrift/ It runs in any modern browser, on desktop or phone, with nothing to install.

## How to play

- Tap a course on the deck at the top, or type `nav` to list headings and `nav <number>` to set one.
- Use the buttons at the bottom: **SCAN**, **CREW**, **NAV**, **END TURN** and **HELP**.
- Type `help` at any time for the full command list.
- Talk to your crew with `crew`, or `crew <name>` to hear a story you have already unlocked. Each crew member has five backstory fragments that unlock through play.
- Trade before long hauls. MERIDIAN refuses courses you cannot afford.
- If you are stranded mid-route, type `tow`. Type `ask rook` first and he may get the tow written off; skip him and the fee becomes debt.
- Broke at a station with nothing to sell? Type `work` for a shift on the docks: 50 ₡ a turn, and it pays off tow debt first.

## Run it locally

The game is one file with no dependencies, so you can open `index.html` straight in a browser. To serve it the way GitHub Pages does:

```
npx serve .
```

Then open the address it prints.

## About this build

`index.html` is the Stardrift terminal deck build (revision r6: command deck, crew, crew backstories, and the tow company rescue with Rook's write-off, tow debt and contractor standing, plus playtest fixes: a 600 ₡ start, the ship's position tracked hex by hex, dock work, and breaches in collapsed borders so no one gets walled in). It was built and reviewed by Corey with an AI working group, and the code comments keep their review stamps.

The longer-term target is Google Play, packaged with Capacitor.

## License

© 2026 Corey Robinson. All rights reserved. You may play the game and read the code, but you may not copy, modify or redistribute it without permission.
