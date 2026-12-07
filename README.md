# Clutched

*New Orleans Pearls*

Cheap oysters near you in New Orleans, in under a minute from opening the app to walking out the door.

## What Clutched is for

Clutched finds oysters. You don't have to know which restaurants serve them, how their menus are laid out, or where one neighborhood ends and the next begins. You open it and see who is shucking right now, what a dozen costs, and how long the walk is.

Happy hour is the cheapest way into a raw bar in this city, so it gets top billing: a banner when specials are live and highlighted cards and oysters. The app is still about oysters, and happy hour never turns it into a drinks guide.

Oyster prices and happy hours change without notice, so every listing says how fresh it is. A deal nobody has re-confirmed stops showing as live. Estimated prices carry a ~. Tips from locals are labeled as tips until a restaurant's own site backs them up. Restaurant owners will soon be able to correct their own listings (see [Coming next](#coming-next)).

You can compare the numbers that decide where you go: price per oyster, half-dozen and dozen prices, happy hour against the menu, and which days and hours a deal runs.

And it shouldn't look like Yelp with a shell icon. Clutched is meant to feel like a naturalist's instrument for one job:

- **The opening.** Nhen's own oyster film plays once, full screen, with "Clutched" set huge in Jacquard 24 and "New Orleans Pearls" underneath. Tap anywhere to skip it. It plays once per visit, and with "reduce motion" on you get a still instead.
- **Plate I.** New Orleans drawn as an oyster shell in the style of an old engraving. The shell's growth rings double as contour lines, the Mississippi crescent cuts across the lip, and Lake Pontchartrain is hatched water at the hinge. Every oyster bar sits on the shell as a pearl in its real position.
- **The logotype.** Bodoni, with that oyster standing in for the "o". Light mode is ink on pearl paper; dark mode is white-line scratchboard. Nothing loops.

## What it does

- Opens straight into results. It asks for your location right away and shows French Quarter picks until you answer. If location is blocked, an address box appears.
- Lists every oyster place, open ones first ("Open now · until 10 pm"). Places that haven't started serving sit under **Closed now** ("Closed now · opens 4 pm"). Nothing is greyed out.
- Puts a price on every card: the happy hour price while it applies today, otherwise the regular menu price, "Market price", a ~ estimate based on what oyster bars that do post prices charge, or **See menu** with a link.
- Shows every happy hour with its start and end time.
- Sorts by Closest, Happy hour, Cheapest (any price you can actually get today, happy hour or menu) or Map.
- Opens a restaurant's card when you tap its name, its row or its oyster on the map: status, walking time, happy hour, oyster prices, hours, **Walk there**, Share and Save.
- Gives each restaurant at most one specialty line, under seven words, only when something is truly remarkable ("Invented charbroiled oysters.").
- Marks restaurants that give their shells back to rebuild Louisiana's reefs.
- Shows a **✓ Verified** date under "You are here". Prices are rechecked every Monday and Thursday; if that ever slips by more than four days, the app says so and tells you to call ahead.
- Offers **Call (504) …** and **Website** wherever hours or happy hour times aren't posted. A happy hour with no posted times reads "Happy hour · call for times".
- Folds out **Oyster manners** above the footer: tip your shucker, mix your own sauce, loosen it with the little fork, slurp it juice and all, and ask where today's oysters are from and whether the shells get recycled.
- Hides an easter egg: tap the oyster "o" in the logo. It spins once and opens a place that's open within a 25-minute walk, favoring live happy hours. There's no label on screen; screen readers hear "Surprise me".
- Follows the phone's dark mode setting. The Dark switch (top right) overrides it and is remembered.

No accounts, no ads, no tracking. Your location stays on your phone ([privacy page](public/privacy.html)).

## Easy to use for everyone

Built and tested for older eyes and hands:

- Atkinson Hyperlegible type (designed for low-vision readers), 18px body text, nothing under 16px.
- AAA contrast (7:1) for text and buttons everywhere, including the prism foil. Nothing faded or tilted.
- Every button at least 44 × 44px (most are 52 to 60px). Works fully by keyboard and respects "reduce motion".
- Plain words: "Open now · until 10 pm", "starts in 1 hr 15 min", "8 am–1 am".
- Checked automatically: `pnpm check-palettes` (contrast math) and `python3 tests/accessibility.py <url>` (an axe-core audit of the page and the open card, plus text size, tap size, fading, tilt, sideways scroll at 320px and 200% text, and keyboard use).

## Colours

Light mode is pearl, ink and a five-colour prism foil. Dark mode is near-black, bone-white ink and a jewel-tone foil. Both are token blocks at the top of `src/finder/finder.css` (`.mf { … }` and `.mf[data-theme='dark'] { … }`), and `pnpm check-palettes` checks both. Code draws the shell map in `src/finder/topo.ts` (styles in `topo.css`). The opening screen lives in `src/finder/Splash.tsx` and `splash.css`.

## Updating restaurants (no coding needed)

Everything lives in `src/deals.json`. On GitHub, open the file, click the pencil, edit and commit.

- **Prices and deals:** `price`, `unit` (`each`, `half-dozen`, `dozen`, or `variable` if not posted), `deal`, `days` (0 = Sunday … 6 = Saturday), `start`/`end` in 24-hour time (`"15:00"`). A deal that runs past midnight just ends earlier than it starts (`"15:00"` → `"01:00"`).
- **Oyster hours:** `hours` lists the 7 days starting with Sunday: `"11:00-22:00"`, `"closed"`, or `null` if that day isn't published. Use the hours oysters are served (MRB's bar is open till 4am, but oysters stop at 10pm). If some days are known and others aren't, the app fills the gaps from the known days and marks them "(est.)". If you don't know any hours, leave `hours` as `null` and the app says "Hours not posted".
- **Regular prices:** `menu.raw` (`each`, `half`, `dozen`), `menu.chargrilled` (`half`, `dozen`), `menu.market: true` for "market price", `menu.items` (every oyster dish and its price as printed), and `menu.url` (the "See menu" link; every spot needs one). Only use prices from the restaurant's own site.
- **`website`** is the restaurant's own site. **`pages`** (optional) lists pages on it that the daily check should always read, such as a menu the home page doesn't link to.
- **`note`** shows on the details screen. Use it for things like "Bar areas only" or a happy hour whose times aren't posted.
- **`source`** is the page you checked; **`verified`** is the date you checked it.
- **After re-checking a spot,** set its `verified` to today. `"updated"` at the top is the oldest `verified` date; after 45 days the app warns visitors the info may be stale.
- **New restaurant:** copy an entry, give it a unique `id`, leave out `lat`/`lng`. The robot maps it.
- **Notable fact:** `lore` is one striking fact, under 7 words, shown on the card (e.g. "Invented charbroiled oysters."). Never a general description; leave it out if there's nothing remarkable.
- **Happy hour gone from the restaurant's page?** Add `"hhUnconfirmed": true` and the app shows it as "call to confirm" instead of a live deal. The daily check removes it once the restaurant's own page shows the happy hour again.
- **Never guess.** No posted price? `"price": null, "unit": "variable"` and the app says "Market price".
- **Regular prices only show if they came from the restaurant itself:** `menu.checkedFrom` must be `"restaurant"` and `menu.checked` the date you read it. Prices copied from menu or review sites are hidden. The app never shows an estimate; with no posted price a card says "Market price" or "See menu". The latest full audit is `data/price-audit-2026-12-06.md`.

### Keeping deals fresh (automatic)

Happy hours change quietly, so nothing is trusted forever.

- **Every restaurant has a `verified` date.** If its happy hour hasn't been re-confirmed in 21 days, the app stops showing it as a live deal (no price, no highlight) and shows "Happy hour · call to confirm" with the phone number. Change the limit with `DEAL_STALE_AFTER_DAYS` in `src/finder/logic.ts`.
- **Every morning at about 6:40 am**, a Claude scheduled task re-checks 7 restaurants, oldest checks first, so each spot gets looked at about once a week. It reads the restaurant's own site, menu, booking page or recent posts. Its checklist is `.claude/skills/verify-oyster-deals/SKILL.md`.
  - Same as before: it updates the `verified` date and publishes on its own.
  - Something changed: it opens a pull request on GitHub with a Was / Now / Proof table. Nothing changes in the app until you merge it.
  - Can't tell (site down, only a blog mentions it): it leaves the entry alone and adds it to a "worth a call" list in the morning notification.
- `"updated"` at the top of `deals.json` is set to the oldest check, so it means "everything checked since this date".

### Daily restaurant check (automatic, 9am)

`.github/workflows/daily-restaurant-check.yml` runs every day at 9am New Orleans time, summer and winter. It uses no AI and no API keys. For each restaurant it:

1. opens the restaurant's own website (`website`, plus any `pages` listed) in a headless browser, follows its menu, happy hour and oyster links, and reads menu PDFs;
2. checks that every price and happy hour time we show is still printed there, word for word. If all of them are, the restaurant gets today's `verified` date;
3. checks the opening and closing times the same way;
4. notes which restaurants' pages changed since the last run;
5. moves the site's ✓ Verified date when it read at least half the sites, then republishes.

It never changes a price on its own, uses review sites or blogs, solves bot checks, or deletes a restaurant. Anything that no longer matches gets listed for a person to fix in `src/deals.json`.

**The report:** each run's page on GitHub (Actions → Daily restaurant check) and the file `data/last-check.md` list prices no longer found on a restaurant's page, pages that changed, sites that couldn't be read, and hours that didn't match.

**Run it now, or for one restaurant:** Actions → Daily restaurant check → Run workflow. Optionally type restaurant ids (e.g. `dragos blue-crab`) or tick "Report only".

### Weekly shell-giving check (automatic, Mondays 9am)

`.github/workflows/shell-giving-check.yml` runs every Monday at 9am New Orleans time, also with no AI and no API keys. It:

1. Reads the [Coalition to Restore Coastal Louisiana's list](https://crcl.org/osrp-restaurants) of restaurants that give their oyster shells back to rebuild reefs. A restaurant whose own address is on the list gets "Gives its shells back to rebuild Louisiana's reefs" on its card, and loses it if it drops off. Another branch of the same restaurant doesn't count: Acme's Metairie branch recycles, but the French Quarter one isn't listed. If the list can't be read, nothing changes and the run shows red.
2. Reads each restaurant's own website for any mention of shell recycling or coastal charities and lists what it found in the report for a person to read. These findings never change the app by themselves.

**The report:** Actions → Weekly shell-giving check, and `data/shell-check.md`. **Run it now:** Actions → Weekly shell-giving check → Run workflow.

### The data robot

`.github/workflows/refresh-data.yml` runs every morning at about 6:17 am (before the deal check) and whenever `deals.json` changes. It:

1. finds map locations for addresses missing them (US Census geocoder, with OpenStreetMap as a fallback);
2. checks that every source link still loads (broken ones are listed in the run summary and in `checks.brokenLinks`);
3. commits the result and redeploys the site.

It never touches prices, deals or times. The daily restaurant check handles those, or you do by hand.

## Going live

Live at **https://nhenalys.github.io/clutched/**. Every change saved to `main` is tested and republished automatically (`.github/workflows/deploy-pages.yml`).

If the site ever stops updating, check that repo **Settings → Pages → Source** says **GitHub Actions**.

**Android:** `.github/workflows/android-package.yml` builds a signed `Clutched.apk` and publishes it on the [android-download release](../../releases/tag/android-download). Open that page on an Android phone, tap Clutched.apk, then Open; if Android asks, allow your browser to install apps. The app opens the live site full screen, so new restaurants and prices show up without a new download.

## Coming next

- Public release beyond the private Google Play library.
- Logins for restaurant owners so they can update their own listings. An owner's edit overrides the checked data and sends Nhen a notification. This runs on WordPress with a ready-made login template rather than a custom system.

## For developers

```bash
pnpm install
pnpm dev                 # local server
pnpm test                # logic + data validation (Node's built-in test runner)
pnpm typecheck
pnpm build && pnpm preview --port 4173
python3 tests/e2e.py     # browser tests at phone + desktop sizes (needs Python Playwright)
pnpm refresh-data        # run the data robot locally (needs internet)
pnpm check-restaurants -- --dry-run dragos   # read one restaurant's site and print the report (needs internet)
pnpm test:robot          # the daily check's safety rules and page reader
```

Code is in `src/finder/`: `logic.ts` (all the rules, tested), `Splash.tsx` (the opening film), `art.ts` (the engraved oysters), `topo.ts` (Plate I and the logo oyster), `location.ts`, `OysterMap.tsx` (Leaflet + oyster markers), `OysterFinder.tsx` (the screen) and `finder.css` (all styling).

Outside services, all free and keyless: OpenStreetMap map tiles, Photon address search (OpenStreetMap data) and Google Maps directions. Fonts are bundled.

## Credits

Opening film by Nhen. Map locations added by the data robot.
