# Accommodation Search Brief — paste this into Claude Code

You are running an accommodation search for me and producing a single local HTML page
with the results. Everything runs locally. No GitHub, Cloudflare, or any account is needed.

---

## 1. Ask me these questions FIRST — do not search before I answer

Ask all of them in one message, then wait.

1.1. **Dates** — check-in and check-out, or number of nights if flexible.
1.2. **Party** — how many adults, how many children, and children's ages.
1.3. **Budget** — the per-night number, and whether it is *lodging only* or *all-in*
     (food, fuel, ferries). These give very different results.
1.4. **Base / travel radius** — where am I starting from, and max travel time.
1.5. **Transport** — do I have a car? If not, the radius must be public-transport or ferry based.
1.6. **Must-haves** — anything non-negotiable (kitchen, AC, parking, pool, walkable to beach,
     quiet, pet-friendly, cancellable booking).
1.7. **Character** — what I'm optimising for in plain words (e.g. "as non-touristy as possible",
     "walkable town", "nothing resort-like"). Keep my wording and use it as a scoring axis.

If I answer only some, ask once more for the missing ones. Do not guess a budget or a date.

---

## 2. Flag hard constraints before spending effort

Before searching, tell me in 2–3 lines if my request is fighting itself. Common cases:

2.1. Peak season or a national/public holiday in the destination country overlapping my dates.
2.2. Last-minute (within ~3 days) combined with a low budget and a "quiet/undiscovered" ask.
2.3. Island or remote destinations where the ferry/flight leg is itself the bottleneck.
2.4. A radius that, at real driving speeds, excludes most of what I named.

Say it plainly, then continue. Do not silently return poor results.

---

## 3. Search method

3.1. **Ask which source to use before opening it.** Some sites are blocked or need
     the user's approval in this environment. Offer, in this order:
     - Booking.com — densest inventory, best for last-minute
     - Airbnb — better for whole houses, kitchens, longer stays
     - Google Hotels — good aggregate price sanity-check
     - Direct hotel/guesthouse sites — best prices, but one at a time
     If a source is declined or blocked, say so and ask for the next one. Never fake results.

3.2. **Shortlist locations first, properties second.** Propose 6–10 candidate towns/areas
     that fit the radius and character, with a one-line reason each. Let me cut the list
     before you price individual properties. This saves most of the work.

3.3. **Verify travel time** for each area from my stated base — real driving time, and ferry
     schedule/duration if applicable. An area that busts the radius gets dropped, not softened.

3.4. **Price what I asked for.** Search the exact dates, exact party composition, and children's
     ages. A price for 2 adults is not a price for 2 adults + 1 child.

---

## 4. Honesty rules — these are not optional

4.1. Every price must be labelled with how it was obtained:
     `live` (you opened the booking page for my dates and read the price) or
     `aggregate` (a listing/summary price that must be reconfirmed at checkout).
4.2. Never state a price you did not actually see. If a source blocks you, mark the row
     `not verified` and say why.
4.3. State what is *excluded* from each price: city/tourist tax, cleaning fee, breakfast,
     parking, ferry, resort fee. These routinely add 10–25%.
4.4. If nothing meets my budget, say so directly and show the cheapest real options above it,
     with the gap stated. Do not quietly relax my constraint to fill the table.
4.5. Note the cancellation policy per row — for a last-minute trip this often matters more
     than €20 of price difference.

---

## 5. Output — one self-contained HTML file

Write a single `.html` file with no external dependencies (inline CSS and JS only), open it
in the browser, and show it to me. Stamp the filename with date and hour, e.g.
`stays_PELOPONNESE_2026-08-13-15.html`, so repeat runs never overwrite each other.

### 5.1. Page head
- `<h1>` with the search, the dates, the party, and a version number (`v1.0`, `v1.1`, …).
- A summary box: the shortlist logic in 2–3 lines, the **best value** pick with the reason,
  and any constraint warning from section 2.

### 5.2. Filter bar (checkboxes, above the table)
Reflect *my* actual criteria, not a generic set. Typically:
- Within budget only
- Free cancellation only
- Kitchen included
- Walk to beach / water
- One checkbox per region or area on the shortlist, so I can narrow by place
Filters combine with AND. Re-applying updates the table live.

### 5.3. Table — one row per property
Columns:
| Keep | # | Area / Property / Type | Price | Included / Excluded | Travel from base | Link |

- **Keep**: a checked checkbox so I can mark the ones I'm holding.
- **Price**: total for the whole stay on top, per-night underneath. Currency as I asked.
  Add a `live` / `aggregate` / `not verified` tag.
- **Included / Excluded**: what the price covers, plus taxes and fees to expect at checkout.
- **Travel from base**: driving time, or ferry leg + duration.
- **Link**: direct booking link, then a small **Hide** button under it.
- Tag the standout row `BEST VALUE`, and say in the summary why it won.

### 5.4. Hide behaviour
Each row has a **Hide** button that removes it from view. A `Show hidden (N)` button appears
above the table and restores everything. Hidden rows and filtered-out rows both just disappear;
make sure the hide rule wins over any responsive/mobile CSS (`display: none !important`).

### 5.5. Styling
Dark theme, readable on a phone. Below ~620px the table collapses to stacked cards with
labelled fields. Nothing should scroll horizontally.

### 5.6. Verify before showing me
Open the file in a browser and actually test it: toggle each filter, click a Hide button,
click Show hidden, and check the console for errors. Report what you tested. If something
is broken, fix it before presenting the page — do not hand me a page you have not clicked.

---

## 6. Iterating

When I ask for a new version, bump the version number in the `<h1>` and the filename,
keep the previous file, and tell me exactly what changed. If I ask you to re-check prices,
re-open the sources live and show the change per row (`↑ €18` / `↓ €10` / unchanged),
with the date and time of the check.

---

## 7. What NOT to do

7.1. Do not deploy, publish, or push anything anywhere. This is a local file for me only.
7.2. Do not enter my personal details, card details, or complete any booking. Give me links;
     I book myself.
7.3. Do not accept cookie/consent banners with "Accept all" — choose the reject/minimal option.
7.4. Do not invent a property, price, or availability under any circumstance.
