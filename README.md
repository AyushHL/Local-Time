# Local Time — Ambient Digital Clock

A sleek, single-file digital clock with a drifting ambient glow background and automatic location-based local time detection. No build step, frameworks, or external dependencies required.

## Features

- **Modern ambient glow UI**: Three slow-drifting radial gradient orbs over a dark obsidian background, paired with a subtle SVG film grain layer to prevent gradient banding.
- **Glassmorphic clock card**: Frosted glass container (`backdrop-filter: blur(28px)`), tabular digits to prevent layout jitter, pulsing colon, seconds readout, AM/PM indicator, and full formatted date.
- **Automatic location & timezone detection**:
  - **Browser fallback (instant)**: Starts immediately with `Intl.DateTimeFormat().resolvedOptions().timeZone` so the clock works offline.
  - **IP geolocation (automatic)**: Queries public IP providers in order (`ipapi.co` → `ipwho.is` → `get.geojs.io`, each with a 5-second timeout) to display your city/country and matching local time.
  - **Browser GPS (on demand)**: Clicking **GPS** uses `navigator.geolocation`, reverse-geocodes via BigDataCloud, and resolves the timezone for those coordinates via `timeapi.io` (falling back to IP detection if denied or unavailable).
- **Timezone metadata**: Displays a live location pill with status indicator and source tag (`IP`, `GPS`, or `BROWSER`), plus the active IANA timezone and UTC offset (e.g., `Asia/Kolkata · UTC+5:30`).
- **Four glow themes**: Switch between **Aurora**, **Ember**, **Ice**, and **Monochrome**.
- **12H / 24H toggle & Fullscreen**: Uses `hourCycle` (`h23` / `h12`) with `formatToParts` so midnight always renders cleanly as `00` in 24-hour mode.
- **Persistent preferences**: Theme and time format are saved in `localStorage` (`loc-clock-theme` and `loc-clock-24h`).
- **Accurate ticking & reduced motion**: Updates via a single second-aligned `setTimeout` and disables animations when `prefers-reduced-motion: reduce` is enabled.

## Usage

1. Open `index.html` directly in any modern browser.
2. The clock immediately displays your browser's local time, then refines the location and timezone via IP lookup.

> **Note:** Browsers usually require `https://` or `http://localhost` to grant `GPS` geolocation permission. Opening `index.html` directly via `file://` still works with automatic IP lookup and the browser timezone fallback.

### Running locally (for GPS support)

```bash
# Python 3
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Controls

Located in the minimal bottom bar:

| Control | Action |
| --- | --- |
| **12H / 24H** | Toggle between 12-hour and 24-hour time format |
| **IP** | Re-detect location and timezone using IP geolocation |
| **GPS** | Request browser geolocation and look up exact coordinate timezone |
| **Color swatches** | Switch ambient glow theme (*Aurora*, *Ember*, *Ice*, *Monochrome*) |
| **FULL / EXIT** | Toggle fullscreen mode |

## External Services Used

Only standard `fetch` requests are made (with no API keys required):

- `https://ipapi.co/json/` (primary IP lookup)
- `https://ipwho.is/` (fallback IP lookup)
- `https://get.geojs.io/v1/ip/geo.json` (fallback IP lookup)
- `https://api.bigdatacloud.net/data/reverse-geocode-client` (GPS reverse geocoding)
- `https://timeapi.io/api/timezone/coordinate` (GPS coordinate timezone lookup)

If all network requests fail or you are offline, the clock seamlessly continues using your browser's timezone.

## Project Structure

```text
.
├── index.html   # Standalone HTML, CSS, and JavaScript
└── README.md
```
