# Immersive journalism — Quarto Reveal.js presentation

## Package contents

```
├── immersive-journalism-quarto.qmd   ← main presentation file
├── custom.css                         ← Reveal.js styles ("night" theme)
├── references.bib                     ← BibTeX bibliography
└── README.md                          ← this file
```

## Requirements

- **Quarto** ≥ 1.4 (https://quarto.org/docs/download/)
- **R** + **RStudio** (recommended) or Quarto CLI
- Internet connection for the first render (Reveal.js is fetched from CDN)

## Rendering in RStudio

1. Open `immersive-journalism-quarto.qmd` in RStudio
2. Click the **Render** button (or press Ctrl+Shift+K)
3. The presentation will open automatically in your browser

## Rendering from the command line (Quarto CLI)

```bash
quarto render immersive-journalism-quarto.qmd
```

Lub w trybie podglądu na żywo:

```bash
quarto preview immersive-journalism-quarto.qmd
```

## Exporting to PDF (optional)

```bash
quarto render immersive-journalism-quarto.qmd --to revealjs
# then in your browser: add ?print-pdf to the URL, print as PDF
```

Or using chromium:

```bash
quarto render immersive-journalism-quarto.qmd --to pdf
```

## Navigation

| Key | Action |
|---------|-------|
| → or Space | Next slide |
| ← | Previous slide |
| F | Fullscreen |
| S | Speaker view (speaker notes) |
| O | Overview |
| B | Blank screen |
| Esc | Exit fullscreen |

## Speaker view

The **S** key opens the speaker window with:
- Current slide preview
- Speaker notes
- Clock and timer
- Next slide preview

## Customization

To change the color theme, edit the YAML header:
```yaml
format:
  revealjs:
    theme: night   # options: night, dark, moon, black, sky, beige, simple, serif, solarized, blood, white
```

To tweak the styles, edit `custom.css`.

## Presentation structure (17 slides)

1. Title slide (YAML)
2. Table of contents (automatic)
3. **Introduction** — definition, relevance in 2026
4. **Milestone I** — birth of the genre 2010–2012
5. Hunger in Los Angeles (2012) — details
6. De la Peña's genre principles
7. **Milestone II** — humanitarian diplomacy 2015
8. Clouds Over Sidra + The Displaced (NYT)
9. **Milestone III** — narrative maturity 2016–2018
10. 6×9 Guardian — hybrid model
11. Comparative review 2012–2018 (table)
12. **Evolution of narrative forms** — the immersion spectrum
13. Narrative models: witness → liquid
14. **Barriers** — monetization
15. Barriers — costs and workflow
16. Barriers — ethics + audience scale
17. **Immersive journalism in the AI era 2024–2026**
18. Outlook for 2030 — opportunities and threats
19. **Conclusions** — 6 research hypotheses
20. Recommendations for newsrooms
21. Summary (timeline)
22. Closing slide — references

## Sources

Presentation based on:
- Reuters Institute, *Trends and Predictions 2026*
- Nonny de la Peña, *Immersive Journalism* (MIT Press, 2010)
- Associated Press, *Journalism and Virtual Reality* (2017)
- iStream Project, Erasmus+ KA220-HED
