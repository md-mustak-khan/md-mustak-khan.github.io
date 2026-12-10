# Md. Mustak Khan — Academic Research Portfolio

[![Website](https://img.shields.io/badge/Portfolio-md--mustak--khan.github.io-1d71e8?style=flat-square&logo=google-chrome&logoColor=white)](https://md-mustak-khan.github.io/)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0002--1472--5953-a6ce39?style=flat-square&logo=orcid&logoColor=white)](https://orcid.org/0009-0002-1472-5953)
[![Google Scholar](https://img.shields.io/badge/Google_Scholar-Profile-4285f4?style=flat-square&logo=google-scholar&logoColor=white)](https://scholar.google.com/citations?user=zZUhNasAAAAJ&hl=en&oi=ao)
[![GitHub](https://img.shields.io/badge/GitHub-md--mustak--khan-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/md-mustak-khan)

Official academic research portfolio hosted on GitHub Pages at **[https://md-mustak-khan.github.io/](https://md-mustak-khan.github.io/)**.

---

## About the Researcher

- **Background:** B.Sc. (Honours) & M.S. in Biochemistry and Molecular Biology, **University of Chittagong**, Bangladesh.
- **Roles:**
  - Lab Manager & Graduate Research Assistant — [Laboratory of Food Bioactives and Molecular Health (FBMH)](https://cu.ac.bd/fbmh)
  - Research Project Lead & Instructor — [BioPC (Bioinformatics Research and Training Center)](https://biopc.org/) (`200+` students trained across cohorts)
- **Research Focus:**
  - ***In vivo* *Caenorhabditis elegans* Stress & Aging Biology:** Solid-media lifespan curves, `37 °C` hourly thermal stress survival, liquid M9 thrashing locomotion, and brood size / progeny toxicity assays.
  - **Phytomedicine & Antioxidant Mechanisms:** *Houttuynia cordata* phytochemical characterization (MS Thesis, 2024–2026), functional food bioactives, and redox resilience.
  - **Bioinformatics & Computer-Aided Drug Design (CADD):** Structure-based virtual screening, molecular docking, ADMET/DFT profiling, network pharmacology, and immunoinformatics vaccine design.

---

## Selected Peer-Reviewed Publications (Q1)

1. **Rahman, M. F., Khan, M. M., Ahmed, M. H., ... & Al-Forkan, M. (2026).**  
   *A multi-level computational analysis identifies Ocimum basilicum phytochemicals as potent inhibitors of the Marburg virus VP40 matrix protein.*  
   **Scientific Reports** (Nature Portfolio), 16, 32082.  
   DOI: [`10.1038/s41598-026-71976-3`](https://doi.org/10.1038/s41598-026-71976-3)

2. **Ahmed, M. H., Khan, M. M., Dutta, S., Rahman, M. F., ... & Rahman, M. A. (2026).**  
   *Molecular Pharming: Advances, Applications, and Future Prospects in Biotechnology and Medicine.*  
   **Engineering in Life Sciences** (Wiley), 26(3), e70075.  
   DOI: [`10.1002/elsc.70075`](https://doi.org/10.1002/elsc.70075)

*(Forthcoming manuscripts under review / in preparation — including multi-epitope Monkeypox vaccine design, AAIUDS psychometric AI modeling, and Houttuynia cordata–C. elegans antioxidant & stress resilience studies — are detailed on [publications.html](https://md-mustak-khan.github.io/publications.html).)*

---

## Site Pages

| Page | Purpose |
|---|---|
| [`index.html`](index.html) | Hero overview, latest updates, core research areas, recent publications, and flagship visual highlights |
| [`about.html`](about.html) | Academic background, research timeline, lab management, BioPC leadership, and competencies |
| [`research.html`](research.html) | MS Thesis overview, *C. elegans* stress/longevity research, computational workflows, and interactive filterable research visuals gallery (`#research-visuals`) |
| [`publications.html`](publications.html) | Peer-reviewed articles, expandable abstracts, APA/BibTeX one-click citation copy, and collapsible key figure strips |
| [`protocols.html`](protocols.html) | Standardized *C. elegans* wet-lab assays and computational pipelines |
| [`resources.html`](resources.html) | Curated searchable directory of `190+` bioinformatics, docking, genomics, R/Python, and academic tools |
| [`teaching.html`](teaching.html) | Bioinformatics Research Internship 4.0 (`90+` enrolled), *In Silico Innovation* (`30+`), and course syllabi |
| [`gallery.html`](gallery.html) | Filterable laboratory benchwork, microscopy, thesis milestones, and symposium photography gallery |
| [`advisor.html`](advisor.html) | Principal Investigators & Academic Advisors at the University of Chittagong |
| [`contact.html`](contact.html) | Academic contact details, social links, and contact inquiry form |

---

## Project Structure

Built as a lightweight static multi-page site (`59` files · `~22 MB` total) designed for zero-build GitHub Pages deployment:

```text
md-mustak-khan.github.io/
├── .gitignore                 # Ignores editor/OS/backup files
├── .nojekyll                   # Skips Jekyll build overhead on GitHub Pages
├── README.md
├── index.html                 # Main entry + 9 subpages (*.html)
├── assets/
│   ├── css/
│   │   ├── styles.css
│   │   ├── styles-extended.css
│   │   └── resources.css
│   ├── js/
│   │   ├── script.js          # Theme toggle (default light), nav drawer, typing effect
│   │   └── resources.js       # Live search & category filtering for tools directory
│   └── video/                 # Short research workflow clips (*.mp4)
├── images/
│   ├── brand/                 # Optimized site icon & logo (logo-main.png)
│   ├── profile/               # Researcher & advisor portraits
│   ├── figures/               # Original figures extracted from published papers
│   ├── research/              # Course and research overview banners
│   └── gallery/               # EXIF-normalized & optimized lab/event photography
└── documents/
    └── in-silico-innovation-syllabus.pdf
```

---

## Features & Tech Stack

- **Core Stack:** Semantic `HTML5`, custom modular `CSS3` (light mode default + toggleable dark theme), and vanilla `ES6+` JavaScript (no external framework or bundler required).
- **Interactive UI:** Category filters and lightbox preview for published paper figures and lab photography, expandable publication abstracts & key figure panels, one-click APA & BibTeX citation copy, and real-time tool directory filtering.
- **Analytics:** Integrated Google Tag Manager (`GTM-N6SNPPTT`) across all HTML pages.

---

## Running Locally

No build step is needed. Preview locally with Python's built-in HTTP server (or any static server such as VS Code Live Server):

```bash
python -m http.server 8000
```

Then open [http://localhost:8000/](http://localhost:8000/) in your browser.

---

## Connect

- **Email:** [mustakkhan.bmb@std.cu.ac.bd](mailto:mustakkhan.bmb@std.cu.ac.bd)
- **ORCID:** [0009-0002-1472-5953](https://orcid.org/0009-0002-1472-5953)
- **Google Scholar:** [Scholar Profile](https://scholar.google.com/citations?user=zZUhNasAAAAJ&hl=en&oi=ao)
- **ResearchGate:** [Md-Khan-420](https://www.researchgate.net/profile/Md-Khan-420)
- **LinkedIn:** [md-mustak-khan](https://www.linkedin.com/in/md-mustak-khan)
- **X / Twitter:** [@md_mustak_khan](https://x.com/md_mustak_khan)

---

© 2026 Md. Mustak Khan. All Rights Reserved.
