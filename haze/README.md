# haze/ — ヘイズモニター / Haze Monitor

This dashboard compares air quality and haze in Malaysia (Kuala Lumpur, Penang, Johor) and Singapore across several data sources. Data points are every 2 hours (12 a day), 30 days back (360 points per series), in UTC+8. The trend chart has a period switch (1W, 2W, 1M every 2 hours; 3M and 6M as daily means of real data only: the monthly archives, Open-Meteo's history and the real slots already loaded), a ⛶ button that shows it over the whole screen (real full screen turned sideways where the browser allows it, as on Android; on iPhone it covers the page and suggests turning the phone), and fills the screen height on a phone held sideways. The charts below it show the last 30, 14 and 7 days; the summary, the diurnal profile, the tiles' maximum and the comparison with the usual level use the last 14 days. It is separate from Sea basic but uses the same colour tokens (Campur.ai palette). The period-switch chart also marks each line's mean (a faint dashed line) and its highest reading (a ringed dot with the value and date), counting real readings only, and lists the same figures under the chart. Its axes stay the same for every period (index 0–250, concentration 0–175 µg/m³) and grow only if a reading goes above them. The diurnal profile has fixed axes too (index 0–160, concentration 0–80 µg/m³), and in the summary the latest value's dot pulses. The separate 30-day, 14-day and 7-day charts were removed because the period switch covers them. One period bar (1W / 2W / 1M / 3M / 6M, default 2W) sits above the trend chart and stays at the top of the screen while scrolling; it sets the period of the trend chart, the diurnal profile, the summary table, the tiles' highest value and the 「いまの空気」 comparison with the usual level (3M and 6M count real readings only, from the same long-period data as the trend chart). Every chart card (trend, forecast, diurnal) has a ⛶ button.

## Pages

The app has three steps, linked by the bar fixed to the bottom of each page:

1. **知る** (`index.html`): current values and the last 14 days, by station and index.
   - Indices are ordered US AQI, Malaysian API (DOE APIMS), PM2.5, NEA, WAQI; the 「いまの空気」 panel shows US AQI when it is live.
   - 「過去7日と向こう5日の予報」: the last 7 days of government readings and CAMS PM2.5, and the next 5 days of MyCMAQ (as a range) and CAMS forecasts, with one tile per day.
   - At the top, 「いまの空気」 shows one station: the one nearest the viewer (📍 button, browser geolocation; the position stays in the browser) or the one they chose. It shows the government index (API / PSI) when it has real readings, otherwise the modelled US AQI. The panel is filled with the colour of the health band, compared with the 14-day average, and the last 24 hours are shown as 12 coloured cells.
   - Health-band colours, worst to best: black, purple, red, dark orange, light orange, yellow, green (`--band-*` in `src.css`). A category name has the same colour on every scale: 危険 black, 非常に良くない purple, 健康に良くない red, 敏感な人に良くない light orange, 普通 yellow, 良好 green. Dark orange is NEA's PM2.5 band II (上昇).
   - Station, comparison mode, sources, series and band scale are under 詳細設定 (folded). The page explanation shows on the first visit, then from the 説明 button.
2. **理解する** (`understand.html`):
   - how the indices differ (purpose, publisher, averaging time, reliability, best use)
   - 「同じ空気、違う数字」: a converter from one PM2.5 concentration to US AQI, PSI, NEA's 1-hour band and multiples of the WHO guideline
   - types and causes of haze
   - seasons
   - sources
3. **アクションする** (`actions.html`):
   - recent haze news, collected from Campur.ai every 3 hours (`data/news.json`): articles per day for the last 30 days, a topic filter and keyword search, and each article's Japanese headline and summary (Campur.ai's machine translation) with a link to the outlet
   - what would end the haze (peat rewetting, burning-free land clearing, accountability, early detection) and key figures
   - what governments and ASEAN have done (table, with sources)
   - company pledges and certification (APP, APRIL, Wilmar, RSPO)
   - what individuals can do
   - sources

## Data sources

| | Source | Indices | How data gets to the page |
|---|---|---|---|
| A | WAQI / AQICN | AQI (Malaysia: DOE's API republished unchanged, the same value as DOE; Singapore: US EPA scale), PM2.5 sub-index (US EPA scale) **Not collected**: WAQI's terms of use do not allow its API data to be redistributed as cached or archived data. A viewer can enter their own token to get the current value only. Earlier collected values are removed by the collector, and the WAQI lines are hidden by default |
| B | Malaysia DOE APIMS | API | **Collected** every hour into 2-hour slots. A browser cannot fetch it because of CORS |
| B | Singapore NEA (data.gov.sg v2) | 24-hour PSI, 1-hour PM2.5 | Collected every run (central region; today and yesterday, plus up to 10 missing days of the last 6 months per run) and also fetched in the browser for the newest hours |
| C | Open-Meteo Air Quality (CAMS model) | PM2.5, PM10, US AQI | Fetched in the browser (hourly values at each location's coordinates; also the 5-day forecast for the forecast chart) |
| — | MyCMAQ (MetMalaysia, WRF-CMAQ) | 5-day PM2.5 forecast | **Collected** when a new run is published (twice a day) into `data/mycmaq.json`. MyCMAQ publishes maps only, so the collector reads the PM2.5 map (Malaysia domain) every 2 hours of the forecast at each station's position and converts the colour to the PM2.5 range of that colour on the map's scale |

Any slot without a value is filled with **simulated values**. These are seeded random numbers that combine a regional baseline, a daily cycle and haze episodes. Legends, tiles and tables label them "模擬" (simulated) or "一部実データ" (partly real). In a partly real series, real readings are shown as dots and simulated stretches are drawn faded.

## Collection (GitHub Actions)

`.github/workflows/collect-haze.yml` runs `scripts/collect_haze.py` at minute 7 of every hour. GitHub sometimes delays or skips scheduled runs under load. Running hourly means each 2-hour slot still gets a reading when one run is missed; the later reading in a slot replaces the earlier one.

- **NEA**: each run reads today and yesterday from data.gov.sg (`pm25` and `psi`, one request per day each) and stores `nea_pm25` / `nea_psi` for the central region; each slot takes its later hour. It also backfills up to 10 days of the last 183 that have no NEA readings yet (requests 1.5 s apart; on HTTP 429 it waits and retries twice; at most about 3 minutes). Days the API returns empty are remembered in `checked.nea` so they are not asked again. The browser's own NEA readings are added on top of the collected ones.
- **DOE**: one request (`/api3/publicportalapims/apitablehourly`) returns every station's hourly API for the last 24 hours; each slot takes its later hour. Each monitor station is mapped to the nearest DOE station within 20 km. If that table fails, the map service's current reading is used. GitHub starts only some of the hourly scheduled runs (3 or 4 a day in November 2026), so reading 24 hours on every run is what keeps the slots filled: a gap appears only if no run starts for about a day. Slots missed before 2026-11-22 cannot be filled (the table has no older data).
- **WAQI**: not collected (see the table above). Each run removes `waqi_*` values stored by earlier versions, so the `WAQI_TOKEN` secret is no longer used.
- **MyCMAQ** (`scripts/collect_mycmaq.py`): reads the list of runs on mycmaq.met.gov.my and, for a new run, the run's `manifest.json` and its `PM25_TOT_d02_*LST.png` maps (every 2 hours, 60 images). The map axes (110°E at x=574, 115°E at x=783, 4°N at y=452, 2°S at y=703) and the 24 colours of the scale are fixed in the script; if the layout changes, the run is skipped and the problem recorded, and the previous forecast is kept. Needs Pillow.
- **News** (`scripts/collect_haze_news.py`): reads Campur.ai's archive search (`https://campur.ai.studio/api/archive/articles?q=…`) for haze words in English, Malay and Japanese, keeps articles that are about haze, fires or air quality in the region, tags them (fire, health, policy, business, air) and writes `data/news.json` (the last 90 days, up to 400 articles, which the page reads). Every article also goes to `data/news/YYYY.json` (one file per year of the article date); nothing is removed from these files, so at least 5 years of news are kept. The site sends no CORS headers, so the page cannot read it directly. The script fetches only when `news.json` is about 3 hours old, so most hourly runs skip it; a failed fetch keeps the previous articles and is retried the next hour.
- **Output files**:
  - `data/archive/YYYY-MM.json`: the permanent monthly record, keyed by slot → station → series. Nothing is removed from it (keep at least 5 years; the only exception is WAQI, whose terms of use forbid archiving).
  - `data/series.json`: the last 14 days (168 slots), which the page reads in preference to other sources. For the older slots of the trend chart's 1M, the page also reads the monthly archives.
  - `data/collect_report.json`: the result of the latest run.
- **Commits**: each run commits its readings (`data(haze): readings …`), so up to 24 commits a day.
- **History**: DOE provides only the last 24 hours, so real data starts from the first collection. A full 14 days of real data takes 14 days to build up.

Format of `data/series.json`:

```json
{ "generated_at": "2026-10-22T14:07:00+08:00",
  "slots": ["2026-10-09T00:00:00+08:00", "..."],
  "stations": { "cheras": { "doe_api": [null, 57, "..."] } },
  "meta": { "cheras": { "doe_api": "DOE Cheras (CA0012, PM2.5)" } } }
```

- Station ids: `cheras` `batumuda` `minden` `sperai` `larkin` `pgudang` `sgcentral`
- Series keys: `waqi_aqi` `waqi_pm25` `doe_api` `nea_psi` `nea_pm25` `om_aqi` `om_pm25` `om_pm10`

## Files and build

- `index.html`, `app.js`: the page.
- `vendor/chart-4.4.1.umd.min.js`: Chart.js 4.4.1 (MIT).
- `haze.css`: built from `src.css` with Tailwind CSS v3. After changing classes, rebuild it:

```
npx tailwindcss@3.4.17 -c haze/tailwind.config.js -i haze/src.css -o haze/haze.css --minify
```

- The pages load `haze.css?v=…` and `app.js?v=…`. When you change `app.js` or `haze.css`, change the `v` value in `index.html` and `understand.html` (for example to the date). Otherwise a browser can keep the old file and use it with the new HTML; the old `app.js` then fails on the new page and nothing is drawn.
