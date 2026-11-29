# Jeremiah Louise Masias | IT Student Portfolio

A responsive personal portfolio built for **CIT 240: Open Source Programming** (Option 1: Vanilla Web Stack). It uses plain HTML5, CSS3 and JavaScript, with no frameworks, and is hosted on GitHub Pages.

**Live site:** (https://jeremiahlouisemasias-lgtm.github.io/portfolio-in-CIT240/)


## About
I am a 4th year BS Information Technology student at West Visayas State University – Lambunao Campus. This site shows my skills, three featured projects and my CIT 240 open source work.

## Features
- Semantic HTML5 structure (`header`, `nav`, `main`, `section`, `article`, `footer`)
- Responsive layout using Flexbox and Grid, with mobile-first media queries at 700px, 1024px and 1280px
- Mobile menu, smooth scrolling, active section highlighting, light/dark theme (saved in the browser) and a project filter
- Accessible details: skip link, keyboard focus styles, ARIA labels and reduced-motion support

## Featured projects
| Project | Stack | Source | Live demo |
|---|---|---|---|
| The Gem of Memorias | HTML5, CSS3, JavaScript | [Repo](https://github.com/miahmih/The-Gem-of-Memorias-STORY-PROJECT) | [Demo](https://tgom.netlify.app/) |
| UCMS (University Clinic Management System) | HTML5, CSS3, JavaScript, PHP, MySQL | [Repo](https://github.com/jeremiahlouisemasias-lgtm/UNIVERSITY-CLINIC) | [Demo](https://jeremiahlouisemasias-lgtm.github.io/UNIVERSITY-CLINIC/) (front end only) |
| Earlier portfolio | HTML5, CSS3 | [Repo](https://github.com/miahmih/protfolio-2-C-windows) | [Demo](https://miahmih.github.io/protfolio-2-C-windows/) |

## Project structure
```
portfolio/
├── index.html     Main page and section anchors
├── style.css      Styles, CSS variables and media queries
├── script.js      Menu toggle, smooth scroll, theme and project filter
├── README.md      Project documentation
└── pictures/      Profile photo and project screenshots
```

## Run locally
1. Clone the repository:
   ```bash
   git clone https://github.com/jeremiahlouisemasias-lgtm/portfolio.git
   cd portfolio
   ```
2. Open `index.html` in a browser, or start a local server and visit http://localhost:8000:
   ```bash
   python -m http.server
   ```

## Deploy with GitHub Pages
1. Push the project to a public GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then **main** and **/ (root)**, and click **Save**.
4. Wait 1–2 minutes, then open the live site link above.

## Credits
Designed and built by Jeremiah Louise Masias for CIT 240.
