# Artist Portfolio — Prototype (CSV-driven)

Static, single-file site for GitHub Pages. Content comes from CSV files in `data/`.

## Structure
- `index.html` — site (no build tools or dependencies).
- `data/site.csv` — site-level settings.
- `data/artworks.csv` — artworks and gallery images.
- `assets/` — drop your real PDFs/images here if you want local hosting.

## Deploy
1. Create a new GitHub repo (public or private).
2. Upload everything in this folder to the repo root.
3. In **Settings → Pages**, set Source = **Deploy from a branch**, Branch = `main` (root).
4. Replace placeholder URLs in `data/*.csv` with your real links.

## CSV Fields
**site.csv** has: `key,value` for:
`name, tagline, bio, email, cv_url, statement_url, headshot_url`

**artworks.csv** has one row per artwork with columns:
`id, title, year, medium, dimensions, description, thumbnail_url, thumb_alt, images, image_titles, featured`
- `images` and `image_titles` are **semicolon-separated lists**.
- Set `featured` to `false` to hide without deleting the row.
