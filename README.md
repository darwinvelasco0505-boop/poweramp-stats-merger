# Poweramp Stats Merger

A free, browser-based utility for combining playback statistics from two or more `.poweramp-backup` files. It preserves the current backup's settings and playlist data while merging track statistics such as `played_times`, `rating`, `played_at`, and `played_fully_at`.

Built for Poweramp users who changed phones or reinstalled the app and want to combine an older listening history with their current library.

**Deployment:** GitHub Pages can serve this repository as a static site by selecting the `main` branch and `/ (root)` in repository Pages settings.

## Privacy

- **Client-side processing:** Track files are opened and processed in your browser.
- **No file uploads:** `.poweramp-backup` files are never sent to an application server.
- **No analytics:** The app does not collect or send usage data.
- **Single-file app:** The interface and merge logic are contained in `index.html`.
- **Third-party libraries:** [JSZip](https://stuk.github.io/jszip/) and [sql.js](https://sql.js.org/) are loaded as browser libraries. They are needed to open the ZIP archives and SQLite database; an internet connection may be required for the first load if they are not cached.

## Features

- Merge a base backup with one or more source backups.
- Sum play counts or keep the highest count.
- Keep the highest rating, keep the current rating, or prefer the old rating.
- Keep the most recent timestamps or retain the current timestamps.
- Match tracks by exact path or use smart matching by normalized path, filename, and normalized title.
- Optionally insert unmatched tracks into the base database.
- Adapt unmatched track paths to the base backup's detected storage prefix where possible.
- Preview matched, updated, unchanged, and newly inserted tracks before export.
- Search and filter the preview and export the diff as CSV.
- Try the merge workflow with demo data.
- Switch between English and Spanish.

## How to use

1. Export the backups you want to merge from Poweramp (**Settings > Export Settings/Data**).
2. Open `index.html` locally or use the GitHub Pages deployment URL after Pages is enabled.
3. Select the **current backup** as the base and add the older backups as sources.
4. Choose the play, rating, timestamp, and track-matching rules.
5. Review the before/after preview and, if needed, export the CSV diff.
6. Download the generated `poweramp-merged-YYYY-MM-DD.poweramp-backup` file.

### Import safely

Always keep the original base backup before importing the merged file.

1. On the phone, open Poweramp and go to **Settings > Import Settings/Data**.
2. Select the generated merged `.poweramp-backup` file.
3. In the import options, uncheck every category except **Ratings / Track Statistics**.
4. Import the file.

Import availability and category names can vary by Poweramp version, so verify the selected categories before confirming.

## Technical overview

Poweramp backups are ZIP archives. This app:

1. Loads `lists-export` and `settings-export` from the selected `.poweramp-backup` archives.
2. Reads track records from the SQLite 3 `lists-export` database with sql.js.
3. Deduplicates repeated track rows and prioritizes the track statistics row where available.
4. Applies the selected merge rules to matching tracks.
5. Updates only available statistics columns in the base database:
   - `played_times`
   - `rating`
   - `played_at`
   - `played_fully_at`
6. Creates a new ZIP from the base archive, replacing only `lists-export` and preserving the base archive's other entries, including `settings-export`, as raw bytes.

Playlist records are not edited. The app can insert new track-statistics rows when unmatched-track insertion is enabled, but it does not add or remove playlist entries.

Track matching and database column support are checked dynamically against the supplied backups. Compatibility with every Poweramp version is not guaranteed.

## Development

The app is self-contained in `index.html`. It has no build step. Open the file directly in a browser or serve the repository with any static web server.

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080/`.

## Disclaimer

This is an independent, unofficial community project. It is not affiliated with or endorsed by Poweramp or Max MP. Use it at your own discretion and keep original backups.

## License

Released under the [MIT License](LICENSE).