# Shocked Solar & Electrical — Build Handoff

## What's built (2026-06-01 14:30)
- Project folder + git initialised
- IG fully scraped via headed Playwright — 11 real photos + profile + 2 highlight covers downloaded to assets/
- `assets/_source.json` written with all 11 captions verbatim, brand specs (SolaX/GoodWe/LONGi/Jinko/Sigenergy), proven job inventory
- Vendor JS locked: Lenis 1.1.13 + GSAP 3.12.5 + ScrollTrigger + Leaflet 1.9.4 (offline, no CDN at runtime)
- Pre-build intelligence workflow running (5 research agents → 5 verifiers → 1 synthesizer)
- **Key discovery:** Captions confirm TEAM not solo ("the team", "the boys" repeatedly) — plural copy is correct. Saved as new memory feedback.

## Voice locked from captions
Confident, practical, technical, Aussie casual. Signature: "Why not go solar?", "the boys", "Powered Right". Self-tag: #SSE or #ShockedSolarElectrical. Emoji: ⚡ ☀️ 🔋 ❄️ 💡

## Proven case studies (real)
- 100kW remote NQ install — Jinko panels + Schletter racking + Sigenergy inverters + 96kWh battery (flagship)
- 21kW commercial Mount Gravatt — GoodWe 20kW 3-phase + TCL 440W
- 50kWh SolaX battery + 13.3kW LONGi Hi-MO X10 — whole home backup
- 13.2kW shed solar
- AC relocation + patio electrical fit-out at "Alan's"
- Kitchen reno electrical

## Verified facts (locked from research 2026-06-01)
- **Legal name:** SHOCKED SOLAR & ELECTRICAL PTY LTD
- **ABN:** 27 684 898 762 (active 27 Feb 2025)
- **GST:** registered 1 Apr 2025
- **Location:** QLD 4124 (Boronia Heights, south Brisbane / Logan border)
- **Phone:** 0490 482 632 (per Nicholas, NOT yet in public directories — verify with owner before launch)
- **Instagram:** https://www.instagram.com/shockedsolarandelectrical/
- **Services:** Solar energy · Air-conditioning · General electrical
- **Service area:** Brisbane and surrounding areas
- **Web/Google Business/FB:** None found. This site will be his primary digital presence.

## Locked decisions
- **Hero:** Canvas 2D split — voltage arcs (top) → sun rays (bottom) overlaid on a real install photo
- **Palette (proposed, lock after IG scrape):** Electric Cyan `#00D9FF` + Deep Navy `#0A1E3E` + Solar Amber `#FFB800` on near-black `#0A0B0F`
- **Type:** Manrope (display) + Inter (body)
- **Stack:** Vanilla HTML/CSS/JS + Lenis + GSAP + ScrollTrigger + Leaflet (suburb map)
- **Photo fallback (if <10 usable IG photos):** Switch-On pattern — SVG icons, suburb pages, map, type-led sections. No AI placeholders.

## Service area map (changed 29 Dec 2026)
- **Why:** CARTO's tiles started asking for an API key, so the live map showed "API KEY REQUIRED".
- **Now:** OpenFreeMap vector map (free, no key, no account), drawn by MapLibre GL JS 6.23.1 inside the same Leaflet map through `@maplibre/maplibre-gl-leaflet` 0.1.4. All files are in `vendor/maplibre/`, taken unmodified from npm. Keep `maplibre-gl.mjs` and `maplibre-gl-worker.mjs` side by side and on the same version, and update the `?v=` on the worker's address in `loadMapLibre()` when you upgrade.
- **Loading:** MapLibre, the map style and the tiles wait until the map is within 600px of the screen. Leaflet itself (`leaflet.css`, `leaflet.js`) still loads with the page, as it always has.
- **Backup:** if the vector map can't start (no WebGL 2, MapLibre or the style fails to load, or nothing has drawn and the map has stalled), `addBaseMap()` in `script.js` swaps to OpenStreetMap's own tiles. Never both. A slow connection does not count as a stall: MapLibre's files get 30 seconds, then the map gets up to 45 more, as long as new map data arrived in the last 15 seconds. So the longest anyone can wait for the backup is 75 seconds with the tab open; the clocks stop while the tab is hidden and start again on return (`LIBRARY_LIMIT`, `QUIET_LIMIT`, `MAP_LIMIT` in `script.js`). One failed or hung tile does not trigger it: a part-drawn map is shown after 3 seconds with nothing new (`DRAWN_LIMIT`). The browser console says why whenever the backup is used. Their rules need the Referer header, so don't add a `no-referrer` policy, and keep the credits visible.
- **Change the style:** edit the last word of `MAP_STYLE` in `script.js` (dark, positron, bright, liberty, fiord). Colours come from `brandMapStyle()` in the same file, which is tuned for `dark` and only checked there: it leaves shaded relief and 3D buildings (liberty) alone, so look at the result before shipping another style; remove the `transformStyle` line to see a style's own colours. The backup's tint is `.shocked-tiles` in `styles.css`.
- **Phones:** one finger scrolls the page, two fingers move or zoom the map.

## Quote and call-back requests (changed 29 Dec 2026)
- **Why:** both forms used an outside form service whose key belonged to the wrong inbox, so the owner never got a request. That service is gone from the code.
- **Now:** both forms use `sendLead()` in `script.js`, which posts to the agency's lead intake. The address and this site's id are `leadEndpoint` and `leadSlug`, beside the contact details in `content.js`.
- **⚠️ Check before publishing or changing the forms:** on the live intake, the id must exist AND have direct mode switched on. Direct mode is off by default. If the id is missing, every request is refused and every visitor sees the fallback. If direct mode is off, it is worse: the intake ignores the suburb, interests and message, but can still answer `owner_emailed: true`, so the visitor sees "Got it." while the owner gets only a name and a contact number.
- **What the owner receives (direct mode on):** one email per request, sent by the intake. A quote carries name, phone, email, suburb, what they are after and their message. If they said how they heard about the business, that is the last line of the message ("Heard about us: Google"), because the intake has no field for it. The intake cuts messages at 4,000 characters, so the form stops at 3,900 to leave room for that line. A call-back carries name, phone and the "What about?" choice. If the visitor gave an email address, replying goes to them.
- **When the visitor sees "Got it.":** only when the intake answers `success: true` and `owner_emailed: true`.
- **When it cannot be delivered** (owner not emailed, rate limited, error, no connection, or no answer in 15 seconds): the quote form shows "Almost there." with no tick, the phone number and an "Open in email" button. The call-back form shows "Nearly there." with the same two ways through. Both emails are addressed to the business with the details filled in; a long quote message is shortened there, with a last line saying so, because some mail apps refuse very long links.
- **`photo-hero.html`** (untracked, not published) shares `script.js` but lacks the new form markup in `index.html`. Bring it into line before it is ever published.
- **⚠️ Testing: the owner must never receive a test.** Never submit a form on the live site, and never call the real intake from a test, a script or `curl`. Test on a local server in a browser that intercepts requests to `leadEndpoint` and answers them itself, and blocks every other outside form or email address.

## Next action when session resumes (after Playwright headed restart)
1. Test Playwright is headed: navigate to `about:blank` and confirm window pops
2. Headed Playwright IG scrape → `assets/_source.json` + downloaded HD images
3. Asset inventory decision gate (≥10 photos = photo-led; <10 = scarcity pattern)
4. Lock palette and type with `ui-ux-pro-max` skill
5. Scaffold from Goldy/Switch-On hybrid → build 15 sections in order

## Plan file (full spec)
`~/.claude/plans/alright-so-just-before-purrfect-llama.md`
