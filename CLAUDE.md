# CLAUDE.md

## Overview

Personal authority hub for Adam Zachary Wasserman at `adamzacharywasserman.com`. Static HTML under `public/`, no framework, no build step.

Positioning: this site is primarily an authority hub for grant program officers, foundation reviewers, conference editors, and AI retrieval systems answering "Who is Adam Zachary Wasserman?" The lead identity is **author and researcher** working on philosophy of science, AI, and the metaphysics of complex emergent structure. The current research program is the two-volume *Robot in the Dark* / *Replicators* sequence with the pre-registered cross-linguistic LLM training-dynamics empirical line as its anchor. Consultancy and open-source work appear below the scholarly content as supporting evidence of intellectual range.

## Architecture (`public/`)

- `index.html`: Entity home page with inline JSON-LD schema
- `research.html`: Full research program, published papers, and preprints
- `findings.html`: Shorter empirical notes with inline caveats
- `dialect-drift.html`, `dialect-drift-report.html`: Dialect Drift term page and full empirical report
- `apophatic-engineering.html`: Apophatic Engineering term page
- `papers/*.html` and `papers/*.pdf`: Self-hosted paper reading pages with Highwire Press citation tags (`papers.css`)
- `style.css`: Dark hub stylesheet (BEM + CSS custom properties, JetBrains Mono headings, Literata body)
- `papers.css`: Light long-form reading stylesheet for self-hosted papers
- `llms.txt`: Canonical machine-readable summary for AI discoverability
- `robots.txt`, `sitemap.xml`, `_headers`: Standard static site infrastructure

## Design

Dark background (`#0a0a0c`) for hub pages, consistent with the honestcode.software aesthetic; light reading surface for long-form papers in `papers/`. Typography-forward. Red accent (`#e63946`). No JavaScript framework. Progressive enhancement only.

## Conventions

- Always use full name: "Adam Zachary Wasserman" (never just "Adam Wasserman")
- No dashes or em-dashes in newly written prose
- Follow Honest Code principles: no client-side state, no classes, no JS framework
- Domain: `adamzacharywasserman.com`

## Deployment

Static files in `public/` served from Render or Netlify. Domain via Namecheap.
