# Densil Raja: Portfolio Website

My personal portfolio as a Java backend developer: who I am, selected projects, experience,
skills, certifications and how to contact me. It is a single, dependency-free HTML page with
inline CSS and JavaScript, so it loads fast and can be hosted anywhere.

<!-- TODO(Densil): add the live link, e.g. "Live site: https://...", and a screenshot. -->

## What's on the page

- **Hero and about:** a short introduction and quick facts
- **Selected work:** SkyOps, VoteX (online polling and voting), Zepto Clone and Employee
  Management, each linking to its repository
- **Experience:** roles and internships
- **Skills:** grouped skill cards and a learning roadmap
- **Certifications**
- **Contact:** email with a one-click copy button, LinkedIn, GitHub, GitLab and LeetCode
- **Résumé menu:** two résumés to download, a Java backend one (`java.pdf`) and a DevOps one (`devops.pdf`)

## Features

- Light and dark theme, following the system setting and remembered in `localStorage`, with
  no flash of the wrong theme on load
- Responsive layout with a mobile menu
- Respects `prefers-reduced-motion`
- Accessible labels on the menu, theme and contact buttons
- No frameworks, build step or tracking scripts; only Google Fonts (Inter, Instrument Serif,
  JetBrains Mono) are loaded from outside

## Files

```
index.html       # the whole site: markup, styles and scripts
java.pdf         # Java backend résumé
devops.pdf       # DevOps résumé
dr-favicon.ico   # favicon
```

## Run locally

No build is needed. Open `index.html` in a browser, or serve the folder:

```bash
git clone https://github.com/densilraja/portfolio-website.git
cd portfolio-website
python3 -m http.server 8000     # then open http://localhost:8000
```

## Deploy

Any static host works. With GitHub Pages: **Settings → Pages → Deploy from a branch**, pick
`main` and `/ (root)`.

## Updating

- Edit the text and project cards directly in `index.html`.
- Replace `java.pdf` or `devops.pdf` with a new résumé using the same file name, so the
  download links keep working.
