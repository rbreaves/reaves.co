# reaves.co assessment

Reviewed 2026-12-22 against `5bd842a77e100039dadfa99ae94b131a9c7c71fa`. Static review only.

Personal Hugo site scaffold using the Hermit theme as a submodule, with a GitHub Pages deploy workflow and custom domain file. At the assessed commit there is no content directory, no static directory, and no posts or pages, so the site would build empty. The workflow runs on pushes to master but its deploy step is gated on the main branch, so deployment never runs; generated Hugo resources are committed despite being ignored.

## Evidence

- `config.toml`
- `.github/workflows/gh-pages.yml`
- `.gitmodules`
- `archetypes/default.md`
- `.gitignore`
- `resources/_gen/assets/scss/scss/style.scss_c16d144eee185fbddd582cd5e25a4fae.json`

## Initial suggestions

- [Fix GitHub Pages workflow branch mismatch](cards/1c7f115c-3047-57e5-af28-00b0a240c44b.md)
- [Add initial site content and static directory](cards/a2085a33-12fc-590b-8a63-a19c574a3832.md)
- [Remove committed Hugo generated resources](cards/722ecd3d-4d21-55cc-8548-a099e6014ecb.md)
