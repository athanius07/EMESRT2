
# EMESRT L7/L8/L9 Tracker — Netlify Package v2.1

**What’s fixed in v2.1**
- Added `connectLambda(event)` to **both** functions (`emesrt.js`, `refresh.js`) so **Netlify Blobs** works in Lambda-compat runtime.
- Keeps weekly **Scheduled Function** (Mon 00:00 UTC) and UI (notes + changelog + CSV).

## Deploy via GitHub (recommended)
1. Create an empty GitHub repo (no README).
2. Upload the **contents** of this folder (so repo root contains `site/`, `netlify/`, `netlify.toml`, `package.json`).
3. In Netlify → **Add new project** → **Import from GitHub** → choose your repo.
4. Configure build settings:
   - **Publish directory:** `site`
   - **Functions directory:** `netlify/functions`
   - **Build command:** *(leave empty)*
   - **Base directory:** *(leave empty)*
5. Deploy. Then open **Site → Functions** and confirm `emesrt` and `refresh` are listed.

## Test endpoints
- JSON (live): `/.netlify/functions/emesrt?cached=0&mandates=1&subnational=1&frameworks=1`
- CSV  (live): `/.netlify/functions/emesrt?format=csv&cached=0&mandates=1&subnational=1&frameworks=1`

## Optional OCR
Set env vars in Netlify **Site settings → Environment variables**:
- `AZURE_OCR_ENDPOINT`
- `AZURE_OCR_KEY`

## Notes
- `@netlify/blobs` is declared in `package.json` and bundled via `netlify.toml`.
- Scheduled refresh populates cached dataset and writes a compact changelog to Blobs.

Generated: 2026-01-27T09:07:00.832808
