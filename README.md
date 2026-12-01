# Personal Developer Portfolio — YuvaIntern Week 1

A clean, modern, and responsive personal portfolio website built with pure **HTML5** and **CSS3** for the **YuvaIntern Web Development Internship (Week 1 – Build the Page Structure)**.

## Project Description

This project showcases a structured, accessible developer portfolio without relying on CSS or JavaScript frameworks such as Bootstrap, Tailwind CSS, React, or Next.js. It emphasizes semantic HTML5 document structure, clean typography, responsive Grid and Flexbox layouts, and beginner-friendly, well-commented source code.

## Features

- **Semantic HTML5 Architecture:** Uses meaningful landmark and content tags (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<figure>`, `<figcaption>`, `<address>`, `<footer>`) along with a keyboard accessibility skip link.
- **Sticky Navigation Menu:** Quick anchor navigation to **Home**, **About**, **Skills**, **Projects**, and **Contact** sections.
- **About Me & Core Focus:** Personal introduction paired with key frontend development focus areas.
- **Technical Skills Grid:** Covers **HTML**, **CSS**, **JavaScript**, **React**, **Next.js**, **Python**, **SQL**, and **Git/GitHub**.
- **Featured Projects Showcase:** Three responsive project cards featuring **SmartAttend**, **QuizQube**, and **Responsive Personal Portfolio**, each with descriptive preview images and technology tags.
- **Accessible Contact Form:** Includes properly labeled `Name`, `Email`, and `Message` fields with native HTML5 validation.
- **Responsive Design:** Adapts cleanly across desktop, tablet, and mobile viewports using CSS Grid, Flexbox, `clamp()` typography, and media queries.

## Technologies Used

- **HTML5** — Semantic structure, accessible form inputs, and media elements
- **CSS3** — Custom properties (variables), Flexbox, CSS Grid, hover transitions, and responsive breakpoints
- **Git** — Local version control and repository preparation

## Project Structure

```text
html-portfolio/
├── index.html                        # Main semantic HTML5 portfolio page
├── style.css                         # Pure CSS3 responsive stylesheet
├── README.md                         # Project documentation
├── Week1_HTML_Portfolio_Report.docx  # Week 1 internship report
├── Week1_Submission_Description.txt  # Internship submission summary
├── images/                           # Portfolio and project preview images
│   ├── developer-workspace.jpg
│   ├── project-smartattend.jpg
│   ├── project-quizqube.jpg
│   └── project-portfolio.jpg
└── screenshots/                      # Browser verification screenshot
    └── portfolio-fullpage.png
```

## Setup Instructions

1. **Clone the repository:**
   ```bash
   git clone https://github.com/PragyaMishra42/yuvaIntern-week1-html-portfolio.git
   cd yuvaIntern-week1-html-portfolio
   ```
2. **Open the portfolio locally:**
   - Double-click `index.html` to open it directly in any modern browser (Chrome, Edge, Firefox), **or**
   - Serve the folder with a local static server (e.g., VS Code **Live Server** extension or `npx serve .`).
3. **Customize personal links (optional):**
   - Update the placeholder email (`your.email@example.com`) and LinkedIn URL in `index.html` with your own profile details.

## Testing & Verification

- Verified semantic HTML5 structure, image `alt` attributes, internal anchor navigation, and form labels/types.
- Inspected rendered output in a Chromium browser across desktop (`1440px`) and mobile (`375px`) viewports and captured a full-page screenshot in `screenshots/portfolio-fullpage.png`.
