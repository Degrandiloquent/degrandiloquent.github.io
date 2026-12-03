# Dyphe Chauke — Portfolio

Personal portfolio website for **Dyphe Chauke**, a full-stack software developer based in Johannesburg, South Africa.

**Live site:** [https://degrandiloquent.github.io](https://degrandiloquent.github.io)

## About

This site showcases my work as a full-stack developer: web applications, APIs, security tooling and AI agents. It includes my experience, technical skills, selected projects, Microsoft certifications and a contact form.

## Tech

- **HTML5** — semantic, accessible markup
- **CSS3** — custom design system with CSS variables, no frameworks
- **JavaScript (vanilla)** — theme toggle, mobile menu, scroll-spy navigation, reveal-on-scroll animations, contact form
- **GitHub Pages** — hosting and deployment

## Features

- Dark and light theme, remembered across visits via `localStorage`
- Responsive layout for desktop, tablet and mobile, with a collapsible mobile menu
- Scroll-spy navigation that highlights the current section
- Reveal-on-scroll animations with `prefers-reduced-motion` support
- Downloadable CV
- Microsoft certification gallery (Fabric Data Engineer Associate DP-700, Azure Data Fundamentals DP-900)
- Contact form that opens the visitor's email app pre-filled

## Project structure

```
degrandiloquent.github.io/
├── index.html            # Main page
├── css/
│   └── styles.css        # Styles and responsive breakpoints
├── js/
│   └── main.js           # Theme, menu, nav and form logic
├── assets/
│   ├── dyphe.jpg         # Portrait
│   ├── dp-700.jpg        # DP-700 certificate
│   ├── dp-900.jpg        # DP-900 certificate
│   └── favicon.svg       # Site icon
└── Dyphe_Chauke_CV.pdf   # Downloadable CV
```

## Run locally

Serve the folder with any static file server, for example:

```bash
python -m http.server 8000
```

Then open http://localhost:8000 in your browser. (If `python` is not found on Windows, try `py -m http.server 8000`.)

## Deploy

The site deploys automatically through **GitHub Pages**. Anything pushed to the `main` branch goes live at [https://degrandiloquent.github.io](https://degrandiloquent.github.io) within a minute or two.

## Contact

- **Email:** dyphebaloyi@gmail.com
- **GitHub:** [Degrandiloquent](https://github.com/Degrandiloquent)
- **Location:** Johannesburg, South Africa
