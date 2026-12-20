# Widget examples

Open **Edit layout → +** beside **Shortcuts**, then paste the JSON or import a local file. Preview never fetches data. To enable one of the network recipes, add it first, then approve its exact endpoint under the card’s **… → Internet access** menu and finish editing.

The source fixtures live under `Tools/fixtures/widget-examples/` in the repository.

## Weekend checklist (local)

```json
{
  "version": 1,
  "id": "widget-my-checklist",
  "title": "Weekend checklist",
  "tone": "primary",
  "items": [
    { "type": "badge", "value": "Weekend" },
    { "type": "text", "value": "Bread, vegetables, tea" },
    { "type": "metric", "label": "Done", "value": "3 / 5" },
    { "type": "progress", "label": "Progress", "value": 3, "max": 5 }
  ]
}
```

## Home status (grouped layout)

```json
{
  "version": 1,
  "id": "widget-grouped-home",
  "title": "Home status",
  "tone": "surface",
  "layout": "grouped",
  "items": [
    { "type": "metric", "label": "Plants watered", "value": "2 / 3" },
    { "type": "metric", "label": "Open tasks", "value": 4 },
    { "type": "progress", "label": "Daily goal", "value": 3, "max": 5 }
  ]
}
```

## Public GitHub repository

```json
{
  "version": 1,
  "id": "widget-github-repo",
  "title": "GitHub Desktop",
  "tone": "tertiary",
  "source": { "kind": "githubRepo", "owner": "desktop", "repo": "desktop" },
  "items": [
    { "type": "text", "value": "Public repository", "path": ["description"] },
    { "type": "metric", "label": "Stars", "value": "—", "path": ["stargazers_count"] },
    { "type": "metric", "label": "Forks", "value": "—", "path": ["forks_count"] },
    { "type": "badge", "value": "GitHub", "path": ["license", "spdx_id"] }
  ]
}
```

## Berlin weather (Open-Meteo)

```json
{
  "version": 1,
  "id": "widget-weather-berlin",
  "title": "Berlin • current conditions",
  "tone": "secondary",
  "source": { "kind": "openMeteo", "latitude": 52.52, "longitude": 13.405 },
  "items": [
    { "type": "metric", "label": "Temperature", "value": "—", "path": ["current", "temperature_2m"], "unit": " °C" },
    { "type": "metric", "label": "Humidity", "value": "—", "path": ["current", "relative_humidity_2m"], "unit": "%" },
    { "type": "metric", "label": "Wind", "value": "—", "path": ["current", "wind_speed_10m"], "unit": " km/h" }
  ]
}
```

Change the title and values to fit your page. Use a new ID if you intend to keep both the original and your edited copy.

[Widget API](Widget-API) · [Back to Wiki](Home)
