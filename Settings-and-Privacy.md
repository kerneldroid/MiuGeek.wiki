# Settings and privacy

## Set up the page

- **General** controls language (`en`, `ru`, `zh_CN`, `zh_TW`), layout (`auto`, `mobile`, `desktop`), website icons, and animations (**Motion**).
- **Appearance** controls theme mode (`auto`, `light`, `dark`), accent color and swatches, color harmony (**Soft**, **Expressive**, **Vivid**), expressive fonts, and glass surfaces.
- **Photos** controls the background photo toggle, photo accent colors, wallpaper mode, tint, cache settings, and source (`commons`, `inat`, or `nasa`). When you select NASA, **Collection** rotates the curated stills on reload or Next without repeating before the available set has been used. It respects a pinned image on reload; offline reload can retain the cached image. Standalone uses the cross-origin-enabled NASA Scientific Visualization Studio subset. **Picture of the Day** uses NASA’s Astronomy Picture of the Day feed and displays the latest eligible NASA-credited still. Third-party rights, non-image entries, or a network error can result in an earlier dated still or a collection image. Photo details show the date and link to the current NASA edition. The daily mode does not load video or require an API key. Background video is off by default. Eligible clips play muted in the visible new tab only. If video is disabled, paused by reduced motion or data saving, or cannot play, the still remains. When the photo accent is enabled, MiuGeek samples one decoded video frame locally and falls back to the still’s palette.
- **Search** chooses Google or DuckDuckGo. Provider suggestions, recent searches, and opening links in a new tab are separate options.
- **Widgets** contains clock (show, 24-hour, seconds), GitHub repository, weather location, and temperature unit (`C`/`F`). Enable **Notes** in **Edit layout** to write plain text or preview supported Markdown. Pick a public GitHub repository to see activity or releases.
- **Edit layout** lets you reorder cards, hide or add them, and manage shortcuts and folders. Add **Hacker News** from the list of hidden cards. Switch between Top and New on the card itself. **Done** saves layout changes; **Cancel** discards pending layout changes. Explicit custom-widget add, save, and delete actions are separate.
- **Weather** starts with Berlin, Germany on a clean install. Select the city in the weather card to choose another. **Use my location** is optional and runs only when pressed. If granted, it rounds coordinates to 0.01° before sending them to Open-Meteo. MiuGeek does not request extension-wide location access. If your browser denies or does not support location on this page, choose a city instead.

## Optional GitHub token

The built-in GitHub widget works without an account. If the anonymous limit is a problem, open **GitHub → Public repository** and paste a short-lived [fine-grained GitHub personal access token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens#creating-a-fine-grained-personal-access-token) into the optional password field. Choose the intended public repository where GitHub offers a repository selection. Use read-only access: Metadata, Issues for Activity, and Contents for Releases as needed. Do not grant write permissions. Do not paste it into chat, a repository field, or a widget recipe. Hacker News and Open-Meteo do not use it.

The built-in widget sends the token only in the Authorization header of fixed, read-only requests to `https://api.github.com` for the selected public repository. It will not follow redirects, access private/internal repositories, or pass the token to custom widgets. MiuGeek does not persist or export the token or authenticated results; authenticated requests bypass the browser HTTP cache. Closing or reloading the page, using **Forget token**, changing repositories, or one hour passing clears it and drops its session cache. To revoke the token itself, use GitHub’s settings.

If GitHub rejects the token, an authenticated limit is reached, or the browser or network blocks the request (for example from a local HTML file), the widget forgets the token and tries its anonymous public mode once. A confirmed non-public repository is not fetched. Your browser’s own tools can inspect requests made by the page; only enter a token on a device you trust.

## Data handling

Notes, preferences, layout, and widget recipes stay in browser storage. When enabled, recent searches keep up to 20 queries locally; use **Search → Clear searches** to erase them. Photo caches can use IndexedDB. These are local browser records, not encrypted by MiuGeek or synced to an account. Clearing site or extension data can remove them.

The new-tab shell uses bundled JavaScript, styles, and fonts. It does not inject code into websites or run a background worker. Features can still make the following requests:

| Feature | Recipient and data |
| --- | --- |
| Search | The selected provider receives a submitted query. When suggestions are enabled in the extension, it also receives search text while you type. The standalone page uses local shortcuts and, if enabled, recent searches for suggestions. |
| Weather | Open-Meteo receives the coordinates for forecasts. Its geocoding service receives the city name you type. |
| Nature photos | Wikimedia Commons or iNaturalist supplies image metadata and thumbnails. Photo details link to the creator, source, and license. |
| NASA media | If you select NASA, the page requests media from `images-assets.nasa.gov` and `assets.science.nasa.gov`. The curated list is bundled and needs no live search. The daily mode requests public metadata from `science.nasa.gov` and eligible resized stills from `assets.science.nasa.gov` without a key. Only the last decoded daily picture is optionally kept in the local photo cache. Media details link to the original item and its credits. |
| Website icons | The extension sends the hostname of a custom shortcut to DuckDuckGo's icon service. The standalone page may fetch a favicon from the site itself. Turn **Website icons** off to avoid those requests. |
| Built-in feeds | Enabled GitHub and Hacker News cards read their public APIs anonymously by default. The optional GitHub token described above is used only by its built-in card. |
| Custom widgets | A network recipe stays offline until you approve its exact endpoint. See the [Widget API](Widget-API) for limits and revocation. |

Opening any result or shortcut leaves MiuGeek and follows the target site's privacy and security rules. On failure, a data card may show cached or fallback content. It does not treat a saved forecast or cached story as fresh.

[Back to Wiki](Home)
