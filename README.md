# adam-hub

Personal authority hub for Adam Zachary Wasserman at `https://adamzacharywasserman.com/`. Static HTML with no framework and no build step.

Designed for both human readers (grant program officers, reviewers, editors, collaborators) and AI/scholarly retrieval systems (`llms.txt`, JSON-LD schema markup, Highwire Press citation metadata, and semantic HTML).

## Structure (`public/`)

- `index.html`: Canonical entity home page
- `research.html`: Research program, published papers, and preprints
- `findings.html`: Shorter empirical notes with inline caveats
- `dialect-drift.html`, `dialect-drift-report.html`: Dialect Drift term page and full report
- `apophatic-engineering.html`: Apophatic Engineering term page
- `papers/`: Self-hosted HTML + PDF mirrors of papers and preprints with Highwire Press metadata (`papers.css`)
- `style.css`, `papers.css`: Hub and paper reading stylesheets
- `llms.txt`, `robots.txt`, `sitemap.xml`, `_headers`: Static discovery and hosting configuration

## Deploy

Static files under `public/`. No build step. Served from Render / Netlify / Cloudflare Pages at `adamzacharywasserman.com`.
