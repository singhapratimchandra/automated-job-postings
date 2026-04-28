# Google Sheet setup (5 min)

You need ONE Google Sheet with TWO tabs: `Config` and `Jobs`. Use the CSVs in this folder.

## Steps

1. Go to https://sheets.new — a blank Sheet opens.
2. Rename it to something like **Job Pipeline**.
3. **Rename the first tab to `Config`** (double-click the tab name at the bottom).
4. **File → Import → Upload → drop `Config.csv`** → choose:
   - Import location: **Replace current sheet**
   - Separator type: **Comma**
   - ❌ Uncheck "Convert text to numbers/dates"
   - Click **Import data**.
5. **Add a new tab** (`+` at bottom-left) and rename it to `Jobs`.
6. With the `Jobs` tab selected, **File → Import → Upload → drop `Jobs.csv`** → choose:
   - Import location: **Replace current sheet**
   - Separator type: **Comma**
   - Click **Import data**.
7. Copy the **Sheet ID** from the URL — the long string between `/d/` and `/edit`:
   ```
   https://docs.google.com/spreadsheets/d/THIS_LONG_STRING_IS_YOUR_SHEET_ID/edit
   ```
8. Paste that Sheet ID as the `SHEET_ID` env var in n8n.

## Verify

- `Config` tab row 1 should be: `key | value`
- `Config` tab should have 4 rows under it (keywords, location, max_results_per_keyword, posted_within).
- `Jobs` tab row 1 should be: `Title | Company | Job Description Summary | Link to Apply | Eligibility | Location | Pay Range | Source | Date Added | Status`
- `Jobs` tab has no other rows yet — n8n fills it.

## Editing later

- **Change keywords/location:** edit the `Config` tab in column B. The next workflow run picks it up automatically.
- **Track applications:** edit the `Status` column in the `Jobs` tab (`New` → `Applied` / `Interview` / `Skip`). The workflow never overwrites existing rows.
