Cardborn Infinite Tower calculator - community-patched copy

This is a modified copy of the Infinite Tower calculator. All credit for the original
calculator and its engine goes to its original author, daddydrag0:
https://daddydrag0.github.io/CardbornTowerCalculator/ These are community corrections
and additions on top of it.

What was added / changed (all in app-patch.txt, with switches at the top of each section)
  - New cards: Samhain, Lord of the Last Harvest, and the Halloween/event cards
    (Jack-o'-Lantern, Candy Golem, Lantern Warden, Solara, Banshee, Headless Horseman,
    Aeon, The Pumpkin King) with normal and Fabled abilities.
  - Skins can appear as enemies; banning a card also bans its skins.
  - Weather stat multipliers for event cards (Rip in Time, New Year's, Glaring Sun, Halloween).
  - Fabled abilities for Usurper and The Crawling Chaos.
  - Floor cap raised to 100,000.
  - Normal Infinite rewards box updated to the new scaling (cards per floor, Void Luck).
  - Fabled Infinite mode (button bottom-left, or open the page with ?mode=fabled):
      enemy HP = normal HP x 1.75 x (1 + floor/100)^0.65, ATK = HP / 2
      (matched exactly against 11 in-game floors from 1 to 6,213),
      all enemies use their Fabled abilities, rewards box shows 1.5x.
  - Various ability-engine fixes (see the numbered sections in app-patch.txt).

How to run it locally
  The page loads its own files, so it needs a small local web server:
    1. Open a terminal in this folder.
    2. python -m http.server 8000
    3. Open http://localhost:8000/

How to host it
  It is a plain static website (no server code, no accounts, no keys).
  Any static host works: GitHub Pages, Cloudflare Pages, Netlify, etc.
  Upload the whole folder as-is (keep the data folder next to index.html).

Saved teams and bans live only in each visitor's own browser (localStorage).
Nothing is sent anywhere.

