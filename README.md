# House Wren

The phone app for House Wren, Jeff's Philadelphia housing scout in the Amethyst Aviary.

- `index.html` is the whole app: a list of nests (listings) with New / All / Saved / Passed tabs. Save and Pass marks stay on the phone.
- `data/nests.json` is written by House Wren on the PC after each scheduled check (8 AM and 6 PM), through GitHub's API.
- It works offline with the last copy it loaded.

The listings are public Craigslist posts. Rejected and dismissed nests are never published.

## Daily Films (`films/`)

A second, separate app: the Mulberry Lyrebird's daily film game. Up to ten films a day picked for Jeff's taste;
tap if seen, hold if not, then swipe, with optional Letterboxd-style half-star ratings, a watch list and a rewatch list.

- `films/index.html` is the whole app; its lists stay on the phone.
- `films/data/today.json` is written by the Aviary on the PC (`Culture\cinema\phone.py`) through GitHub's API.
  It holds only film titles, years, posters, short overviews, why each was picked, and the ids of answers received.
- Answers go from the phone to a private topic that only Jeff's PC reads; the topic is never published here.
