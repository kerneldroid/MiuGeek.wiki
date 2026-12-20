# Widget API 1

Custom widgets are declarative JSON cards. They can display text, badges, metrics, and progress. They cannot run JavaScript, load HTML, or call arbitrary endpoints.

## Import and edit

1. Open **Edit layout** using the pencil. Use **+** next to **Shortcuts**.
2. Paste a recipe or import a `.json` file. **Preview** renders without fetching data; **Install widget** saves a local copy.
3. Use the installed card’s **…** menu in **Edit layout** to edit, hide, delete, or manage network access. Keep the recipe’s ID when editing.
4. Choose **Done** to retain the layout or **Cancel** to discard pending layout changes. Explicit add, edit, and confirmed delete operations are already saved.

## Recipe reference

```json
{
  "version": 1,
  "id": "widget-my-chores",
  "title": "My chores",
  "tone": "primary",
  "items": [
    { "type": "text", "value": "Water the plants" },
    { "type": "badge", "value": "Home" },
    { "type": "metric", "label": "Completed", "value": 2 },
    { "type": "progress", "label": "Goal", "value": 2, "max": 5 }
  ]
}
```

| Key | Accepted values |
| --- | --- |
| `version` | The recipe contract version, currently `1` |
| `id` | Unique `widget-` prefix followed by 2–31 lowercase letters, digits, or hyphens; the first character after the prefix must be a letter or digit |
| `title` | Nonblank text, up to 52 characters |
| `tone` | `surface` (default), `primary`, `secondary`, or `tertiary`; color comes from the active theme |
| `layout` | Omit for default presentation, or use `"grouped"` for connected rows |
| `items` | One to eight item objects |
| `source` | Optional public data source; see below |

Each item needs `type` and `value`. Text, badge, and metric values accept a finite number or a string up to 240 characters. Metrics and progress also require a nonblank `label` up to 60 characters. A metric can append a `unit` up to 16 characters. Progress requires a nonnegative finite number; its optional positive `max` defaults to 100 and cannot exceed 1 billion. Each item can have a `path` only when the recipe has a `source`. A path holds one to eight field names or array indexes. Missing, incompatible, or unavailable data uses the static `value`.

MiuGeek supports up to six custom widgets, each up to 16 KiB of UTF-8 JSON. Unknown keys, types, and source kinds are rejected. Strings are displayed as text, not interpreted as markup.

## Public data and approval

Supported sources:

- `{ "kind": "githubRepo", "owner": "desktop", "repo": "desktop" }` reads one public repository’s metadata. Example path: `["stargazers_count"]`.
- `{ "kind": "openMeteo", "latitude": 52.52, "longitude": 13.405 }` reads current temperature, humidity, wind, weather code, and daylight status. Example path: `["current", "temperature_2m"]`. Coordinates must be within ±90° latitude and ±180° longitude.

After adding a network recipe, go to its **… → Internet access** menu in **Edit layout**. Review the exact HTTPS URL, approve it, and finish editing. The grant is tied to the recipe and endpoint; changes or removal invalidate it. You can revoke it at any time. Older endpoint-only approvals require reconfirmation without reinstalling the recipe.

Network requests use GET, omit credentials and referrers, reject redirects, and have an eight-second timeout and a 64 KiB JSON response limit. Custom data is not saved to browser storage. The page doesn't fetch for this widget while it is hidden, the tab is in the background, or layout editing is active. There are no tokens, custom headers, proxies, or arbitrary URLs. Services may rate-limit requests. Standalone HTML cannot bypass the browser's cross-origin restrictions.

[Ready-to-import examples](Widget-Examples) · [JavaScript and theme API](Mini-Material3) · [Back to Wiki](Home)
