# Notes for Claude

## Link previews (Telegram, WhatsApp, Discord)

Lessons from getting the previews to work:

- **Telegram skips the preview if the page is too big.** It gave up on the ~2.2 MB doubts page
  even though the Open Graph tags were right at the top; Discord showed it fine. Keep `index.html`
  small (tens of KB) and load bulky data from a separate file (the doubts site uses `threads.json`).
- **Telegram saves each link's preview and keeps reusing it.** After changing the page, send the
  link to **@WebpageBot** in Telegram to refresh it, then re-share.
- **GitHub Pages can serve the old copy for up to ~10 minutes after a deploy.** Refreshing too
  soon re-saves the old preview. To test right away, share the link with `?v=2` (any new value)
  on the end: that fetches a fresh copy and Telegram treats it as a new link.
- No `og:image` means a text-only card; add a 1200×630 picture for a big preview.
- This cloud environment can't open `*.github.io` (network policy), so check the published
  files via the Actions run, or ask the owner to open the page.

## Testing on phones

- **Test scrolling with real finger swipes, not code.** `window.scrollTo` and `scrollTop`
  move a page that a finger can't (e.g. `overflow: hidden` on html/body), so a code-only
  test passes while the site is stuck on a real phone (Satvik Map list, 2026-10-08).
- In Playwright, swipe with raw touch events over CDP: `Input.dispatchTouchEvent` with a
  `touchStart`, a run of `touchMove` steps, then `touchEnd`, and read `scrollY` after.
  `Input.synthesizeScrollGesture` and `mouse.wheel` don't scroll in headless phone emulation.
- Reproduce the bug on the live version first, then show the fix passes the same test.
- The cloud environment blocks cdnjs: for tests, serve libraries from npm (`npm pack`)
  through `page.route`, and strip the `integrity` attributes.

## Writing the notes (Ashish's rules)

- **Stay on satvik food.** Notes say what you *can* eat: no onion, no garlic, no caffeine.
  Never mention egg, meat or other non-veg, not even as a warning; a place that isn't pure
  veg just doesn't get the badge. Talking about it dilutes the point of the site.
- **Only what Ashish said.** Badges (`pureVeg`, `fullySatvik`) and facts come from him,
  never from a guess ("it's mostly desserts, so probably pure veg").
- **No visit timelines** ("eight years", "ten years ago"): the repo is public. A place's own
  history is fine ("started in the pandemic", "open since the 80s").
- **Name people** (owners, captains, chefs) when Ashish gives the name; he wants them credited.
- Don't compare two places in their notes, or name one in another's note (e.g. Prem vs Om Chole Bhature).
  Branches of the same owners are fine to mention together (Gulati and Veg Gulati).

## Pinning places

- Use the **"Satvik Map sites"** cloud environment: it allows `nominatim.openstreetmap.org`
  (place search), `tile.openstreetmap.org` (map tiles, for screenshots) and `iteachc.github.io`.
  `www.google.com` is allowed too, but the auto-mode safety check stopped repeated Google Maps
  lookups; don't work around it. `share.google` links stay blocked.
- Search Nominatim with a `viewbox` around the area and `bounded=1`, a real User-Agent, and at
  most one request a second. Use its lat/lon and say in `keep` that the pin is from OpenStreetMap.
- Small shops are often not on OpenStreetMap. Then ask Ashish for an original photo (the phone
  saves where it was taken) or a full Google Maps URL from a browser (it contains `@lat,lng`).
  Don't place a pin from memory.
- Neighbourhood pages (e.g. Chandni Chowk) are `AREAS` in `build.js`.
