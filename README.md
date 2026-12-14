# Anupom Sutradhar Personal Portfolio

A professional, responsive personal portfolio website for Anupom Sutradhar, Computer Science and Engineering student and Junior Software Developer at Leading University.

## Overview

The four-page website presents professional information, education, experience, technical skills, software projects, and contact information using the approved Luxury Professional design system.


## Technologies

- HTML5
- CSS3
- Google Fonts

No JavaScript, frontend framework, CSS framework, or external UI library is used.

## Website Pages

- `index.html` - Home page, profile, and featured projects
- `about.html` - Biography, education, academic results, experience, and skills
- `projects.html` - Four detailed software project sections
- `contact.html` - Contact information and FormSubmit contact form

## Projects Featured

1. UniFind - University Lost and Found Mobile Application
2. BloodBud - Blood Donation Mobile Application
3. A Smart Bangla Programming Compiler
4. Employee Payroll System

Verified project repositories:

- [UniFind](https://github.com/Anupom-Sutradhar/Lost-and-found-app)
- [BloodBud](https://github.com/Anupom-Sutradhar/Final-Project)
- [Smart Bangla Compiler](https://github.com/Anupom-Sutradhar/Bangla_Compiler)
- [Employee Payroll System](https://github.com/Anupom-Sutradhar/Payroll-System)

## Folder Structure

```text
Personal-Portfolio/
├── .gitignore
├── .vscode/
├── index.html
├── about.html
├── projects.html
├── contact.html
├── README.md
├── favicon.svg
├── css/
│   └── style.css
├── cv/
│   └── Anupom Sutradhar CV 2026.pdf
├── images/
│   ├── profile/
│   │   └── profile-portrait.webp
│   └── projects/
│       ├── bloodbud/
│       ├── employee-payroll-system/
│       ├── smart-bangla-compiler/
│       └── unifind/
├── _originals/ (ignored source-image archive)
└── _project-docs/ (ignored assignment and reference documents)
    ├── Master Project Guideline.txt
    ├── Mini Project_1_FL-26.pdf
    ├── PROJECT_CONTEXT.md
    └── website-reference/
```

## Run Locally

Open `index.html` directly in a browser, or use a local static server:

```powershell
python -m http.server 5500
```

Then visit `http://localhost:5500`.

## Alert Button

The Alert button displays a CSS-only notification rather than opening a JavaScript alert. It is implemented with the CSS `:target` pseudo-class because JavaScript is not allowed in this project. The alert and confirmation notices have keyboard-focusable links for opening and closing.

## Submission Links

- Code repository: [https://github.com/Anupom-Sutradhar/anupom-sutradhar-portfolio.git]
- Live website: [ anupom-sutradhar-personal-portfolio.vercel.app ]

## Project Assets

The pages use optimized WebP images stored in `images/profile/` and `images/projects/`; original image files are archived under `_originals/`.


