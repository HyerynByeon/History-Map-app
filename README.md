# History Map

An interactive map of world history. Numbered pins show how many stories are recorded at each place; tap one to open a bottom sheet of events (battles, revolutions, executions, mysteries, discoveries and more), read a short summary, and watch the event replay on the map as an animation with English narration and subtitles.

**235 stories · 213 places**, from the Battle of Marathon (490 BC) to the Gulf War (1991), including the main topics of the Cambridge IGCSE History (0470) syllabus.

## Features

- Real street map (OpenStreetMap data, CARTO tiles), with a built-in world map as a fallback
- Pins clustered by zoom level, coloured by category, with the story count on each pin
- Category filters, search by place, event or year
- Slide-up sheet with tabs per category, and a detail view for each event
- Animated replays: armies, ships, planes, explosions, fire, smoke and map props move across the map, scene by scene
- English narration (Web Speech API) with subtitles, pause, restart and mute
- Saved stories (bookmarks), kept on the device
- Installable as an app (PWA): home-screen icon, full-screen, works offline once loaded

## Run it

It is a static site with no build step: `index.html`, `manifest.webmanifest`, `sw.js` and ``.

- **Quick test on a computer:** in this folder run `python3 -m http.server 8000`, then open http://localhost:8000
- Opening `index.html` directly as a file also works, but the offline / install features need it to be served over http(s).

## Put it online (free)

### Option A: Netlify Drop (easiest, about 1 minute)
1. Go to https://app.netlify.com/drop
2. Drag this whole folder onto the page.
3. You get a public `https://….netlify.app` link. (Create a free account to keep it and rename it.)

### Option B: GitHub Pages (best for a portfolio)
1. Create a new public repository on GitHub, e.g. `history-map`.
2. Upload all the files in this folder (all 10 files; there are no sub-folders).
3. In the repository go to **Settings → Pages**, set **Source** to *Deploy from a branch*, branch `main`, folder `/ (root)`, and save.
4. After a minute your app is live at `https://<your-username>.github.io/history-map/`.

## Install it on a phone

- **Android (Chrome):** open the link, then tap the download button on the map's right-hand controls, or the ⋮ menu → *Install app* / *Add to Home screen*.
- **iPhone (Safari):** open the link, tap Share → *Add to Home Screen*.

## Tech

Plain HTML, CSS and JavaScript in a single page · Leaflet 1.9 for the map · CARTO basemap tiles (© OpenStreetMap contributors © CARTO) · amCharts geodata as an offline-style fallback world map · Google Fonts (Outfit, Manrope) · Service worker for offline caching · Web Speech API for narration.

## Credits and notes

- Map data © OpenStreetMap contributors; map tiles © CARTO. CARTO's free basemaps are intended for non-commercial and low-volume use.
- Event descriptions are short summaries of well-documented history; animations simplify positions and timing.
