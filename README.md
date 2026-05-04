# Aperture — Orion Sales Intelligence Dashboard

**Build:** v20260503-2356  
**Live URL pattern:** `https://<username>.github.io/<repo>/app.html`

## What's in this bundle

| File | Size | Purpose |
|------|------|---------|
| `app.html` | 2.1 MB | Main app — open this in browser |
| `index.html` | 1 KB | Auto-redirects to app.html |
| `aperture-data-conferences.json` | 28 KB | **45 cyber/OSINT/LE conferences with TRM recommendations (UPDATED WEEKLY)** |
| `aperture-data-eb2.json` | 419 KB | 132 country×vertical Easy Button playbooks |
| `aperture-data-endpoints.json` | 33 KB | Orion endpoint definitions |
| `aperture-data-deals.json` | 14 KB | SFDC deal data |
| `aperture-data-profiles.json` | 36 KB | Sales rep profiles |
| `aperture-data-orgchart.json` | 17 KB | Org chart data |
| `aperture-data-partners.json` | 17 KB | Partner data |
| `aperture-data-playbooks.json` | 9 KB | Sales playbooks |

## How to deploy to GitHub Pages

1. Create a new GitHub repo (or use existing `Aperture` repo)
2. **Settings → Pages → Source: main branch / root**
3. Upload all 10 files from this folder to the repo root (drag-select them all)
4. Wait 90 seconds for GitHub Pages to build
5. Visit `https://<username>.github.io/<repo>/app.html`

## Weekly conference updates

To update conferences without re-uploading the 2 MB HTML:

1. Get the latest `aperture-data-conferences.json` (28 KB)
2. Drag-and-drop into your GitHub repo
3. Commit — done in 30 seconds
4. Users see new conferences on their next page load (or hard-refresh)

## Browser caching tip

If users see stale content after an update, share this URL once:
`https://<username>.github.io/<repo>/app.html?v=YYYYMMDD`

Each new date forces a fresh load.
