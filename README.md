# Helix

**The Living Document Mesh for Adobe Express.**

Your deck is not a file. It is a microservice with a desired state — bound to live data, continuously reconciled, and intelligently branched. Update the master once and fifty variants heal themselves.

Built on three layers:

| Layer | What it does |
| --- | --- |
| **Document Mesh** | A graph database modelling every document, slide, text block, and image as a node — masters linked to variants by derivation edges, data bindings as live edges, brand voice as constraint nodes. |
| **Reconciliation Engine** | A Kubernetes-style control loop that diffs a declarative spec against the live DOM every 5 seconds and applies surgical patches on drift — propagating through derivation edges to every variant. |
| **Multi-Agent Swarm** | Narrative, Data, Brand Voice, Visual, Compliance, and Recording agents on a shared message bus. |

Plus **semantic rewrite** (describe an intent, not a search string) and **recording intelligence** (one walkthrough → leave-behind summary, follow-up deck, coaching report).

## Contents

- `index.html` — single-page site (dark, dependency-free, self-contained)
- `Helix_Technical_Architecture_v1.pdf` — technical whitepaper
- `whitepaper/whitepaper.html` — whitepaper source (renders to the PDF via headless Chrome)

## Status

Pre-seed. A working proof of concept connects an Express canvas to a Google Sheet and auto-generates three personalized variants while preserving the master layout. Public beta targeted for **September 2026**.

## Local preview

```sh
python3 -m http.server 8000
# → http://localhost:8000
```

## Rebuilding the whitepaper PDF

```sh
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless --disable-gpu --no-pdf-header-footer \
  --print-to-pdf="Helix_Technical_Architecture_v1.pdf" \
  "file://$PWD/whitepaper/whitepaper.html"
```

## Contact

Areeb Abdul Ghani — areebghani359@gmail.com — Bengaluru, India
