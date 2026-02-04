# Hemant Kumar - Professional Portfolio

A minimalist, professional portfolio website hosted on GitHub Pages. Designed to showcase CV, Cover Letter, and Personal Statement with a focus on clean design, gradient aesthetics, and smooth animations.

## 🚀 Quick Setup Guide

### 1. Repository Setup
1. Create a new public repository on GitHub named `portfolio`.
2. Clone it to your computer or upload files via the browser.

### 2. File Organization
Ensure your files match this structure exactly:

```text
portfolio/
├── index.html
├── .gitignore
├── README.md
├── documents/
│   ├── Hemant_Kumar_CV.pdf
│   ├── Hemant_Kumar_Cover_Letter.pdf
│   └── Hemant_Kumar_Personal_Statement.pdf
└── images/
    └── profile-photo.jpg
```

**Note:** You must manually create the `documents` and `images` folders and place your actual files there. The `index.html` file is configured to look for these specific filenames.

### 3. Contact Form Setup (Formspree)
The contact form requires a free Formspree ID to send emails to you.
1. Go to [Formspree.io](https://formspree.io) and sign up (Free).
2. Create a **New Form**.
3. Name it "Portfolio Contact".
4. You will get a specialized URL like `https://formspree.io/f/xvngrzol`.
5. Open `index.html` in a text editor.
6. Find the line: `<form id="contact-form" action="https://formspree.io/f/YOUR_FORM_ID" method="POST">`.
7. Replace `YOUR_FORM_ID` with the code from your URL.

### 4. Deploying
1. Push your files to GitHub.
2. Go to your Repository **Settings**.
3. Click **Pages** in the left sidebar.
4. Under **Source**, select `Deploy from a branch`.
5. Under **Branch**, select `main` (or `master`) and folder `/ (root)`.
6. Click **Save**.
7. Wait 1-2 minutes. Your site will be live at `https://[your-username].github.io/portfolio/`.

## 🛠 Features
- **Modern Tech:** Pure HTML/CSS/JS, no external dependencies.
- **Animations:** Intersection Observer for scroll-triggered fade-ins.
- **Typography:** Professional Times New Roman serif font stack.
- **Responsiveness:** Full mobile support with hamburger menu and touch-optimized tap targets.
- **Dynamic Features:** "Back to Top" button, Active Link highlighting, Form validation.

## 🔄 Updating Content
- **Photo:** Replace `images/profile-photo.jpg`.
- **Documents:** Replace files in `documents/` folder (keep filenames same).
- **Text:** Edit `index.html`.
