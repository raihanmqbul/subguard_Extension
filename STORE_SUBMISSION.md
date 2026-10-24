# CoolingOff: store submission guide

Packages are in `release/` (run `npm run release` to rebuild):
- `coolingoff-chrome-1.0.0.zip`  -> Chrome Web Store
- `coolingoff-edge-1.0.0.zip`    -> Microsoft Edge Add-ons (same build as Chrome)
- `coolingoff-firefox-1.0.0.zip` -> addons.mozilla.org
- `coolingoff-source-1.0.0.zip`  -> upload as "source code" on addons.mozilla.org

Links to enter everywhere:
- Homepage:       https://subguard.calmbraintools.com/
- Privacy policy: https://subguard.calmbraintools.com/privacy.html
- Terms:          https://subguard.calmbraintools.com/terms.html
- Support email:  support@calmbraintools.com

## Listing text

**Name:** CoolingOff - Impulse Purchase Blocker  (Firefox: CoolingOff - Shopping Impulse Blocker)

**Short description (max 132):**
Stop impulse buying. Adds a Cool off button next to Buy and Add to cart, then asks: buy it or bury it?

**Category:** Shopping (Chrome/Edge) / Shopping or Productivity (Firefox)

**Long description:**
You didn't need it. You almost bought it anyway.

CoolingOff puts a "Cool off" button right next to Buy and Add to cart on major shopping sites. One click freezes the purchase for 24 hours, 72 hours or 7 days (30 minutes or 1 hour on food delivery sites). When time is up, you decide: buy it, or bury it. No shame, no budgeting lectures.

HOW IT WORKS
1. Click "Cool off" next to the buy button, or use the prompt at checkout.
2. The item waits in your list with a countdown. You get a notification when time is up.
3. Choose Buy It or Bury It. Every item you bury adds to your "Money Kept" total.

FEATURES
- Cool off button beside Buy / Add to cart / Reserve on Amazon, Temu, AliExpress, Shein, Daraz, eBay, Walmart, Etsy, Noon, Flipkart, Steam, Booking.com, Airbnb, foodpanda and more
- 24h, 72h or 7-day pause (30 min / 1 hour for food delivery)
- Equal-weight Buy / Bury buttons, no pressure either way
- Money Kept tracker, per currency
- Add anything by hand, export your history as CSV

PRIVACY
- No account, no tracking, no analytics
- Your list is stored only in your browser and never sent anywhere
- Full policy: https://subguard.calmbraintools.com/privacy.html

Free. Optional "buy me a coffee" tip, never required.

## Chrome / Edge: single purpose
"Helps users pause before buying online by letting them freeze a purchase for a set time and decide later."

## Permission justifications
- **storage**: saves the user's cooled-off items, settings and totals on their own device.
- **alarms**: schedules the moment a cooldown ends so the user can be reminded.
- **notifications**: shows a notification when a cooldown ends.
- **Access to listed shopping sites (content script)**: places the "Cool off" button next to the site's buy button and reads that item's name and price when the user clicks it. Only the listed shop domains; no other sites.
- **Access to subguard.calmbraintools.com/thanks only**: our own thank-you page, shown after an optional tip. A tiny script there tells the extension a tip was completed so it stops showing the tip prompt for a while. It reads nothing from the page and sends nothing anywhere.
- **Remote code**: none. All code is packaged in the extension.

## Data usage disclosure (Chrome "Privacy practices" tab)
- The extension does not transmit any user data off the device, so leave all "collected data" categories unchecked.
- Certify: not sold to third parties; not used for unrelated purposes; not used for creditworthiness or lending.
- Read each question yourself before ticking: the form is your legal declaration.

## Firefox: notes to reviewers (paste into "Notes for reviewers")
- Source and build steps: see BUILD.md in the source zip (`npm ci` then `npm run build:firefox`, Node 20+).
- The linter warning "Unsafe assignment to innerHTML" comes from React DOM's own library code in `chunks/`. The extension's own code never assigns innerHTML; the injected overlay uses `textContent` and a closed Shadow DOM.
- To test: install, open https://www.amazon.com/s?k=headphones. A red "Cool off" button appears next to each "Add to cart". Click it, choose a duration, then open the toolbar popup to see the item in the list.
- The extension has one extra content script that runs ONLY on https://subguard.calmbraintools.com/thanks (our own page) to record a completed optional tip locally. No network requests are made by the extension. No data is collected (manifest declares `data_collection_permissions: none`).
- Add-on id: coolingoff@calmbraintools.com. Minimum Firefox 140 (desktop) / 142 (Android).

## Assets you need to prepare
| Store | Needed |
|---|---|
| Chrome | 1 to 5 screenshots **1280x800** (or 640x400), small promo tile **440x280**, optional marquee 1400x560 |
| Edge | 1 to 10 screenshots **1280x800**, store logo **300x300**, optional promo tiles |
| Firefox | At least 1 screenshot (any reasonable size, e.g. 1280x800); icon is in the package |

Suggested screenshots: (1) Cool off button beside Add to cart on Amazon, (2) the duration choice popup, (3) toolbar popup with items in "Purgatory", (4) Reckoning screen (Buy It / Bury It), (5) Money Kept counter.

## Before every submission
- [ ] `COFFEE_URL` in `src/shared/constants.ts` is the LIVE Lemon Squeezy checkout link (not test mode)
- [ ] `npm run lint`, `npm test`, `npm run release` all pass
- [ ] Website live with /privacy.html and /terms.html
- [ ] Bump `version` in `manifest.base.json` for every update
