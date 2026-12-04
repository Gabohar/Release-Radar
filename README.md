# Release-Radar
A foobar2000 script for JScript Panel 3 (ES5) that gradually scans local library artists to detect new music releases and display alerts in the panel.

# Release Radar (`v1.0.0`)

A **foobar2000** script for **JScript Panel 3 (ES5)** that gradually scans local library artists to detect new music releases and display alerts in the panel.

## Key Features

* **Artist Extraction & Normalization:** Reads foobar2000 library items (`$if2(%album artist%,%artist%)`), normalizes full-width characters and whitespace, skips empty entries or `Various artists`, and builds a sorted unique artist list.
* **Daily Batch Scanning with Cursor:** Processes configurable batches (default: `25` artists per run/day), persists `scan_cursor`, and resumes automatically across sessions or hourly while open.
* **Data Sources & Fallback Chain:**
* **MusicBrainz:** Primary source (score threshold, `MBID` caching, and romaji/alias resolution).
* **Wikidata:** Secondary lookup in Japanese (`ja`) and English (`en`) when MusicBrainz does not resolve the artist.
* **iTunes Search API:** Album fallback lookup (configurable storefront country, default: `JP`).


* **HTTP Transport & Rate-Limit Handling:** Runs requests via PowerShell (`Invoke-RestMethod`) using temporary files under `release_radar_tmp/`, with timeouts and automatic retry on `429` / `503` responses.
* **Release Classification & Persistent Filters:** Categorizes albums into `studio`, `live`, and `compilation` (filtering out singles, short EPs, remixes, demos, etc.) with context-menu toggles saved to state.
* **Release History & Deduplicated Alerts:** Stores known releases per artist to establish a baseline on first scan and queues subsequent new releases into `pending_alerts`.
* **UI & Context Menu:**
* Percentage progress bar while scanning and a green completion banner when finished.
* Green header and alert list formatted as `YYYY-MM-DD - Album - Artist [Studio]` (or `YYYY` when month/day are unavailable).
* Right-click menu to force the next batch, reset/rescan the batch, clear alerts, simulate a test alert, toggle category filters, and copy status and alerts to the clipboard.


* **Local JSON Persistence:** Saves artist cache, known release history, pending alerts, cursor position, and category preferences to `release_radar_state.json` inside `fb.ProfilePath`.

---

## Requirements

* **foobar2000** (Windows)
* **JScript Panel 3** (tested with ES5-compatible scripting)
* **Windows PowerShell** (`powershell.exe`) and `WScript.Shell` / `Scripting.FileSystemObject` enabled for outbound JSON requests

---

## Installation

1. Open **foobar2000** and add a **JScript Panel 3** panel to your layout.
2. Right-click the panel and open **Configure...** (or the script editor).
3. Paste the **Release Radar (`v1.0.0`)** script and save.
4. Ensure your **foobar2000** Media Library is indexed so `fb.GetLibraryItems()` returns your library tracks.

---

## Configuration (`CONFIG`)

You can adjust defaults at the top of the script before running:

| Option | Default | Description |
| --- | --- | --- |
| `stateFile` | `fb.ProfilePath + "release_radar_state.json"` | Path to the JSON state and cache file. |
| `tempDir` | `fb.ProfilePath + "release_radar_tmp\\"` | Temporary folder used for PowerShell HTTP output files. |
| `dailyBatchSize` | `25` | Number of artists processed per batch run. |
| `mbDelayMs` | `2000` | Delay (ms) between MusicBrainz calls. |
| `wikidataDelayMs` | `1200` | Delay (ms) between Wikidata language queries. |
| `itunesDelayMs` | `3200` | Delay (ms) for iTunes Search API fallback calls. |
| `retryRateLimitMs` | `4500` | Backoff delay (ms) before a single retry on `429` or `503`. |
| `httpTimeoutMs` | `9000` | Polling timeout (ms) waiting for PowerShell response output. |
| `mbMinScore` | `75` | Minimum MusicBrainz artist search score required to cache a match. |
| `userAgent` | `"ReleaseRadarFoobar2000/1.0.0 (contact@example.com)"` | Custom `User-Agent` header sent to APIs. |
| `itunesCountry` | `"JP"` | Two-letter country code for iTunes Search API queries. |
| `showCategoryTag` | `true` | Appends `[Studio]`, `[Live]`, or `[Compilation]` to displayed alerts. |
| `allowedCategories` | `studio`, `live`, `compilation` (`true`) | Initial category filter defaults when no saved preference exists. |

---

## Context Menu Actions

Right-click the panel to access:

* **Force scan next batch now:** Runs the next batch of artists immediately regardless of `last_run_date`.
* **Mark alerts as read (clear):** Clears `pending_alerts` and saves state.
* **Reset and scan next batch:** Resets in-memory scan state/queue and starts the next batch.
* **Copy status & alerts to clipboard:** Copies current status, active filters, and formatted pending alerts.
* **Simulate test alert:** Adds a sample alert to verify UI rendering, header color, and clipboard output.
* **Include Studio albums / Include Live albums / Include Compilations:** Toggles category filtering and persists changes to `release_radar_state.json`.

---

## How Baseline & Alerts Work

* **First scan for an artist:** Records existing matching releases into `known_releases` without generating alerts, establishing a clean baseline for your current library.
* **Subsequent scans:** Any newly discovered release ID not present in `known_releases` is added to history and pushed to `pending_alerts` (when its category is enabled).

---

## Notes & Troubleshooting

* **Public API rate limits:** MusicBrainz and iTunes Search API enforce rate limits. If `HTTP` errors show `429` or `503`, increase `mbDelayMs`, `itunesDelayMs`, or `retryRateLimitMs`, or reduce `dailyBatchSize`.
* **Temporary files:** Temporary `req_*.json` files in `release_radar_tmp\` are deleted after each request completes or times out; you can safely delete leftover files there if foobar2000 was closed mid-scan.
* **Repository hygiene:** Consider ignoring `release_radar_state.json` and `release_radar_tmp/` in `.gitignore` so personal library history and temporary files are not committed.
