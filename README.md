# Ski Forecast · Multi-resort Intelligence

A simple, Spanish-language ski weather dashboard for ten resorts across the Pyrenees, Andorra and the French Alps.

## Resorts

- La Molina
- La Masella
- Baqueira Beret
- Grandvalira
- Ordino Arcalís
- Pal Arinsal
- Boí Taüll
- Les 2 Alpes
- Alpe d'Huez
- Val Thorens

## V1 dashboard

Choose a resort from the dropdown. No resort is selected on first load; after selection, the application updates the location, three representative elevation bands, webcam tiles and local reference links.

The dashboard starts with a plain-language **24-hour TL;DR** and a model-agreement confidence label. It also reports the most recent significant snowfall event found in the previous seven days of hourly model history for the selected elevation. “Significant” means at least approximately 1 cm in a six-hour window; the displayed event can combine adjacent snowy windows. This is a model estimate, not an observed snow report.

1. **Next-day detail:** four explicit 6-hour windows over the next 24 hours, including snowfall, temperature, precipitation probability, wind direction/speed, gusts, freezing level, humidity and a weather-code summary.
2. **72-hour timeline:** six fixed 6-hour snowfall bars, with base / middle / summit selection.
3. **Seven-day view:** one card per day with daily snowfall, temperature, precipitation, gusts, freezing level and a daily confidence level based on model dispersion.
4. **Live webcams:** immediately after the seven-day view, with 2–4 individual camera tiles where the provider exposes stable camera players or thumbnails, plus direct official links as fallbacks.
5. **Elevation heatmap:** 6-hour snowfall windows at three representative elevations.
6. **Model comparison:** individual snowfall totals for available Météo-France, ECMWF IFS and ICON feeds, plus a median and minimum-to-maximum spread.
7. **Mountain conditions:** average temperature, maximum gust and average visibility over the next 24 hours.
8. **Local source links:** resort-specific snow report, official weather, webcams and community reports.

A sticky quick-navigation bar stays visible while scrolling and highlights the current section; on mobile it becomes horizontally scrollable.

## Forecast data and local sources

The live weather chart requests model forecasts from the [Open-Meteo Forecast API](https://open-meteo.com/en/docs) for each resort and elevation band. It attempts:
- Météo-France Seamless
- ECMWF IFS 0.25°
- ICON Seamless

Unavailable model feeds are skipped. If all selected model requests fail at one elevation, the app requests Open-Meteo Best Match for that point.

For the Spanish Pyrenees and Andorra resorts, the local reference links now add the most relevant regional sources: [Meteocat](https://www.meteocat.com/) for La Molina and La Masella/Catalonia, MeteoAran and the [Lauegi Val d’Aran bulletin](https://lauegi.conselharan.org/) for Baqueira, and [Meteo.ad](https://www.meteo.ad/) for Grandvalira, Ordino Arcalís and Pal Arinsal. [Infonieve](https://www.infonieve.es/) remains the practical cross-check for resort status, snow depth, webcams and user reports.

For the French Alps resorts (Les 2 Alpes, Alpe d'Huez and Val Thorens), the local reference links prioritise the official resort weather / snow information, webcams, [Météo-France's Alpes du Nord mountain forecasts](https://meteofrance.com/alpes-du-nord), [Skipass Météo](https://www.skipass.com/meteo/) for human interpretation, and [Bergfex](https://www.bergfex.com/) for quick snow maps and elevation views.

For a broader Alps cross-check strategy, use the national mountain-weather services where the resort is located: Météo-France for the French Alps and Pyrenees, MeteoSwiss for Switzerland, GeoSphere Austria / Alpenverein Bergwetter for Austria, and Meteomont for the Italian Alps. Windy remains useful for comparing ECMWF, GFS and other model runs, while [Meteoblue MultiModel](https://www.meteoblue.com/weather-maps) is now linked directly in the dashboard for side-by-side ECMWF, ICON, GFS and AROME comparison. These are review sources rather than automatically blended inputs; a resort website or national service may include local observations, warnings or forecaster interpretation that a numerical API cannot reproduce.

**Important V1 limitation:** local pages are linked, not ingested. The live charts are generated from Open-Meteo model feeds; Infonieve and French resort pages are manual cross-check sources in this version. No third-party comments or snow-report data are scraped or republished. Automated use of Infonieve data would require a permitted structured feed/API and appropriate access rights.

## Universal forecast cross-checks

Windy and Snow-Forecast are now shown for **all ten resorts**, regardless of country.

- **Windy:** the dashboard creates a location-specific Windy map link using the selected resort's middle-elevation coordinates and opens the snow overlay. Choose/compare the available models inside Windy. Windy's URL parameter documentation describes links using an overlay plus latitude, longitude and zoom.
- **Snow-Forecast:** the dashboard links to the resort's top-mountain forecast. These pages also provide selectable top / middle / base elevations where supported.
  - La Molina: [Snow-Forecast](https://www.snow-forecast.com/resorts/La-Molina/6day/top)
  - La Masella: [Snow-Forecast](https://www.snow-forecast.com/resorts/Masella/6day/top)
  - Baqueira/Beret: [Snow-Forecast](https://www.snow-forecast.com/resorts/Baqueira-Beret/6day/top)
  - Grandvalira: [Pas de la Casa sector](https://www.snow-forecast.com/resorts/Pas-de-la-Casa/6day/top). Snow-Forecast lists Grandvalira as individual sectors rather than one combined domain forecast, so this is a representative sector link, not a whole-domain forecast.
  - Boí Taüll: [Snow-Forecast](https://www.snow-forecast.com/resorts/Boi-Taull/6day/top)
  - Ordino Arcalís: [Snow-Forecast](https://www.snow-forecast.com/resorts/Ordino-Arcalis/6day/top)
  - Pal Arinsal: [Snow-Forecast](https://www.snow-forecast.com/resorts/Pal-Arinsal/6day/top)
  - Les 2 Alpes: [Snow-Forecast](https://www.snow-forecast.com/resorts/Les-Deux-Alpes/6day/top)
  - Alpe d'Huez: [Snow-Forecast](https://www.snow-forecast.com/resorts/Alpe-d-Huez/6day/top)
  - Val Thorens: [Snow-Forecast](https://www.snow-forecast.com/resorts/Val-Thorens/6day/top)

These services are **external review sources**, not direct inputs to the in-app numerical consensus in V1. This separation is intentional:
- Windy is a visualisation platform for multiple numerical weather models. Some models shown in Windy may overlap with model families already requested from Open-Meteo, so it should not automatically be counted as another independent forecast.
- Snow-Forecast says its raw weather input is NOAA GFS, then it estimates surface conditions across a roughly 1 km digital elevation model using lapse rates and its own snow conversion. This gives it useful mountain-specific processing, but its underlying weather input overlaps with GFS.
- The dashboard does not scrape, embed or republish their data. It opens their original pages for side-by-side human review.

Windy Point Forecast API is a separate paid product for production machine-readable data; its testing API is explicitly for development only and returns modified/shuffled data. Windy's published Point Forecast Professional plan is €990/year, and ECMWF data is excluded from that product. For this free V1, use the public Windy website link instead of integrating its API. Review current [Windy Point Forecast terms](https://api.windy.com/point-forecast/pricing) before considering an API integration.

## Forecast interpretation

- The central snowfall estimate is the median of the model feeds that successfully return data.
- The displayed range is the minimum-to-maximum across those feeds; it is not an ensemble probability interval.
- The median is not a validated weighted blend and model feeds are not necessarily statistically independent.
- Snowfall, wind and visibility values are model forecasts, not measurements on the mountain.
- The three elevation points per resort are representative bands, not piste-level microclimate forecasts.
- The model set and coverage can vary by location. Météo-France may not return a result outside its supported domain; the app then uses the models available for that location.

## Resort elevation bands

The elevation values are representative base / middle / upper points for comparing forecast conditions. They are intentionally approximate, not a claim that every point corresponds to a lift station or exact summit:

| Resort | Base | Middle | Upper |
|---|---:|---:|---:|
| La Molina | 1,667 m | 2,100 m | 2,537 m |
| La Masella | 1,600 m | 2,150 m | 2,535 m |
| Baqueira Beret | 1,470 m | 2,030 m | 2,580 m |
| Grandvalira | 1,710 m | 2,200 m | 2,640 m |
| Ordino Arcalís | 1,940 m | 2,228 m | 2,625 m |
| Pal Arinsal | 1,550 m | 1,950 m | 2,560 m |
| Boí Taüll | 2,040 m | 2,390 m | 2,751 m |
| Les 2 Alpes | 1,650 m | 2,600 m | 3,500 m |
| Alpe d'Huez | 1,860 m | 2,590 m | 3,330 m |
| Val Thorens | 2,300 m | 2,700 m | 3,230 m |

## Publish with GitHub Pages

1. Open this repository → **Settings** → **Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**.
4. Click **Save**. GitHub will display the published website URL in the Pages section.

Expected URL: https://scotiepipen23.github.io/Ski-forecast-pepito/

Commits to `main` automatically trigger deployment.

## Mobile layout

The dashboard is responsive and has been tuned for Safari on modern iPhones (including iPhone 15 and later):

- Uses the iOS safe-area insets for notches, the Dynamic Island and bottom home indicator.
- Keeps the resort selector and action buttons full-width and touch-friendly.
- Shows the next 24 hours first as four 6-hour windows with detailed mountain-weather metrics, followed by a 72-hour chart with 12 six-hour bars.
- Replaces the wide desktop elevation table with compact 4-column, time-labelled heatmap cells on small screens.
- Stacks source cards and keeps the model comparison and condition summaries compact.
- Re-renders the snowfall chart when rotating between portrait and landscape breakpoints.

## Local preview

Run `python3 -m http.server 8080` from the repository folder and open http://localhost:8080.

## Security

- The repository and website are public by choice.
- No API key, account credential or server secret is required in the frontend.
- Do not commit passwords, tokens, private keys or personal information.
- The app uses a public forecast API directly from the browser.

## Safety and terms

This is not an avalanche bulletin, lift-status feed, road report or guarantee of resort conditions. Check official avalanche bulletins, resort operations and local guidance before skiing.

Open-Meteo attribution is required and free use is subject to its current terms and fair-use limits. Check the current [Open-Meteo terms](https://open-meteo.com/en/terms) before commercial use or high-volume requests.
