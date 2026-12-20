# Install and update

## Desktop extension

1. Open **Latest release** from the [project README](https://github.com/kerneldroid/MiuGeek#get-it). Download the `-Extension.zip` asset and extract it to a permanent folder.
2. Open `chrome://extensions` in Chromium or Google Chrome. Enable **Developer mode**.
3. Choose **Load unpacked**. Select the extracted directory that contains `manifest.json`, not the ZIP. When working from a source checkout, select its `MiuGeek/` directory.
4. Open a new tab. MiuGeek settings live in the new-tab page. If another extension controls the new-tab page, disable that override first.

To update an unpacked copy, replace its files **in the same folder**, then click **Reload** on its card at `chrome://extensions`. Do not remove the installed copy first. Keeping the same folder and browser profile preserves its extension identity and local storage. This release is not a Chrome Web Store update.

## Standalone HTML

1. Download the `-Mobile.html` asset from the latest release, or [build](Build) it locally.
2. Open the saved file in a modern Chromium browser with Popover API support. A file preview that doesn't execute JavaScript can't run it.
3. Keep opening the **same file in the same browser**. Moving or renaming a file, or switching how Android opens it, can change its storage context. Keep the earlier file until you've verified access to your notes and settings.

The standalone page embeds its UI, scripts, icons, and fonts. It does not install as an extension or replace the browser's new tab. Data feeds and remote photos still require network access. The browser may restrict cross-origin requests, local storage, and geolocation for local files. Use manual city selection if geolocation isn't offered or fails.

[Back to Wiki](Home)
