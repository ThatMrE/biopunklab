# Biopunk Lab

Public website for [Biopunk Lab](https://biopunklab.com), an open-access community biolab in San Francisco.

**Live site:** https://biopunklab.com

Biopunk Lab is part of the wider [Biopunk community](https://biopunk.community).

## Pages

- `index.html` — home
- `membership.html` — tiers and how to join
- `community.html` — members and projects
- `tour-the-lab.html` — interactive lab tour
- `faq.html` — membership, safety, and events
- `global-map.html` — community biolabs around the world

## Local preview

Static files are served from the repository root.

```bash
python3 -m http.server 8080
```

Then open http://localhost:8080.

`community.html` loads members and projects from `netlify/functions/roster.js`. That function needs `AIRTABLE_TOKEN` and `AIRTABLE_BASE_ID` (see `AIRTABLE-SETUP.md`). Those variables are set in Netlify, not in the repo.

## Deploy

The site deploys on Netlify. `netlify.toml` publishes this directory, bundles functions with esbuild, and sends security headers on every response.

## License

[MIT](LICENSE). Copyright 2026 Elliot Roth.
