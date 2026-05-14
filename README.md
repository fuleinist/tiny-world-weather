# tiny-world-weather

> Live meteorological data as a navigable 3D world.

## Concept

Weather grid cells update in real time. Temperature drives terrain elevation (hot = mountain peaks, cold = low valleys). Precipitation fills cells with water depth. Wind bends trees and scatters particles. Pressure systems appear as fog banks and storm clouds. You pan the world to watch a front move across the map.

## Data Sources

- **Primary:** [Open-Meteo](https://open-meteo.com/) â€” free, no API key, global hourly/weekly forecast
- **Historical:** NOAA Climate Data Online
- **Live radar:** National Weather Service radar tiles (optional overlay)

## Terrain Mapping

| Weather State | Tile / Terrain |
|---|---|
| Temperature < 0Â°C | Snow |
| Temperature 0â€“15Â°C | Grass + tufts |
| Temperature 15â€“25Â°C | Grass + flowers |
| Temperature > 25Â°C | Sand / dry grass |
| Temperature > 35Â°C | Lava (heat extreme) |
| Precipitation > 5mm | Water, depth = amount |
| Heavy rain | Deep water + ripple animation |
| Snow | Snow tiles + particle drift |
| Fog | Reduced visibility overlay |
| Wind > 40 km/h | Tree sway intensity, debris particles |

## Core Components

```
tiny-world-weather/
â”œâ”€â”€ index.html              # Standalone app (tiny-world-builder embed)
â”œâ”€â”€ src/
â”‚   â”œâ”€â”€ weather.js         # Open-Meteo API fetch + mapping logic
â”‚   â”œâ”€â”€ world-sync.js       # World state â†’ tiny-world-builder adapter
â”‚   â””â”€â”€ particles.js        # Wind/snow/rain particle overlays
â”œâ”€â”€ data/
â”‚   â””â”€â”€ regions.json        # Grid definition for supported regions
â”œâ”€â”€ README.md
â””â”€â”€ package.json
```

## Getting Started

```bash
npm install
npm run dev          # http://localhost:3000
```

Add a region in `data/regions.json`:

```json
{
  "id": "london",
  "name": "London",
  "lat": 51.5074,
  "lng": -0.1278,
  "gridSize": 10,
  "cellKm": 5
}
```

Run the sync worker:

```bash
node src/weather.js --region london
```

This fetches the 7-day hourly forecast from Open-Meteo and writes a `world.json` file that `world-sync.js` consumes and pushes into tiny-world-builder's world model.

## Real-Time Refresh

Set up a cron job or GitHub Actions workflow to refresh every 15 minutes:

```yaml
# .github/workflows/weather.yml
on:
  schedule:
    - cron: '*/15 * * * *'
jobs:
  update:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm install && node src/weather.js --region london
      - uses: EndBug/add-and-commit@v9
        with:
          message: "weather update $(date -u +%Y-%m-%dT%H:%M)"
```

## Agent Integration

Install [tiny-world-builder-agentkit](https://github.com/fuleinist/tiny-world-builder-agentkit) as a dependency:

```bash
npm install @fuleinist/tiny-world-builder-agentkit
```

Agent tools exposed:
- `query_weather_cell(lat, lng)` â€” get current conditions for any cell
- `get_forecast(lat, lng, days)` â€” pull forecast without visiting the browser
- `set_alert(lat, lng, threshold)` â€” watch a cell, notify when crossed

## TODO

- [ ] Support multiple overlapping weather layers (temp + precip + wind)
- [ ] Wind particle direction system
- [ ] Storm track animation from forecast data
- [ ] Lightning flash overlay
- [ ] Historical replay mode (rewind a past weather event)

## License

MIT