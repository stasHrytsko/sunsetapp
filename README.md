# Sunset Valencia

Should you go out for the sunset tonight? The app scores each evening of the coming week from 0 to 100, explains the verdict, and suggests where in Valencia to watch it.

## How it works

- **Astronomy** (`src/lib/sunCalc.js`) — sunset time, golden hour and sun azimuth.
- **Weather** (`src/api/weather.js`) — hourly cloud cover by layer (low, mid, high), humidity, visibility, wind and pressure from Open-Meteo, plus PM10 / PM2.5 from the Open-Meteo air-quality API, taken at the hour of sunset.
- **Scoring** (`src/utils/scoring.js`) — a weighted score from those factors, with an ideal range for each and a plain-language verdict.
- **Spots** (`src/config/locations.js`, `src/utils/spotRanking.js`) — five viewpoints around Valencia, ranked by the type of sunset expected; you can add your own.

## Calibrating the score

The formula is meant to be tuned against reality: note the score each evening, look at the actual sunset, and after a couple of weeks adjust the factor weights, the ideal ranges and the verdict thresholds in `scoring.js`.

## Stack

React 18 and Vite. No backend; all data comes from free public APIs.

```bash
npm install
npm run dev
```

> The interface is in Russian.
