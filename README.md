# Brennan Grady | Engineering Portfolio

Biomedical engineering student with an electrical engineering minor at the University of Colorado Boulder. This portfolio documents my PCB design, assembly, bring-up and measurement work in ECEN 3730 (Fall 2026).

## Selected projects

| Project | Key result | Report |
| --- | --- | --- |
| Golden Arduino | ~76% lower measured near-field noise | [PDF](reports/board-3.pdf) |
| Switching noise: good vs. bad layout | 3.3× quiet LOW noise in the poor layout | [PDF](reports/board-2.pdf) |
| 555 timer LED driver | 495.52 Hz measured vs. 500 Hz target | [PDF](reports/board-1.pdf) |
| Power distribution network noise | ~68% less switching noise with nearby 1 µF | [PDF](reports/lab-5.pdf) |
| 555 timer characterization | ~12× faster unloaded rise time for TLC555 | [PDF](reports/lab-2.pdf) |

## Website

Open `index.html` locally to preview the portfolio. To publish it, create a public GitHub repository called `engineering-portfolio`. Upload the contents of this folder (not the outer folder) to the `main` branch, including `assets/` and `reports/`. In **Settings → Pages**, select **Deploy from a branch → main → /(root)** and save. The site address will be `https://YOUR-USERNAME.github.io/engineering-portfolio/`.

## Update the portfolio

- `index.html`: homepage and case studies. Duplicate a project card and case study to add a new board; give both a matching unique anchor ID.
- `style.css`: shared visual styles.
- `assets/`: original report figures cropped for the website.
- `reports/`: original PDF reports.

No build tools or dependencies are required. Review PDFs, figures, personal information and course sharing requirements before publishing publicly. The course manual is not included. The original reports remain unchanged; the site summarizes reported findings and distinguishes experimental limitations. CAD source, BOMs, Gerbers, firmware, Board 4 and other research projects were not included because those files were not provided.
