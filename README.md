# Ahmed Alrehaili - Academic Portfolio

Professional academic portfolio website for Ahmed Alrehaili, showcasing research in Blockchain, IoT, Cloud Computing, and Technology Acceptance Models.

## 🌐 Live Website

**GitHub Pages**: [https://sooslover.github.io/ahmedalrehaili_site/](https://sooslover.github.io/ahmedalrehaili_site/)

**Custom Domain** (if configured): [https://ahmedalrehaili.com](https://ahmedalrehaili.com)

## ✨ Features

- **Responsive Design**: Professional academic presentation optimized for all devices
- **Automatic Scholar Metrics**: Daily updates from Google Scholar via GitHub Actions
- **Publications Management**: Full publication list with search functionality
- **Contact Form**: Integrated with Formspree for email submissions
- **Dark/Light Mode**: Theme toggle with localStorage persistence
- **Academic Profiles**: Links to Google Scholar, ResearchGate, ORCID, and institutional profiles

## 🚀 Deployment

### GitHub Pages (Automatic)
The site automatically deploys to GitHub Pages when changes are pushed to the `main` branch.

### Vercel (Alternative)
The site is also configured for Vercel deployment with `vercel.json`.

## 📊 Automatic Scholar Metrics

Google Scholar metrics are automatically fetched daily at 2 AM UTC via GitHub Actions.

**Manual trigger**: Go to Actions → "Update Google Scholar Metrics" → Run workflow

## 📁 Project Structure

```
ahmedalrehaili_site/
├── index.html              # Main HTML file
├── assets/
│   ├── css/
│   │   └── style.css      # All styles
│   ├── js/
│   │   └── main.js        # Interactive functionality
│   └── img/               # Images and icons
├── data/
│   ├── metrics.json       # Scholar metrics
│   └── publications.json  # Publications list
└── .github/
    └── workflows/
        ├── deploy-pages.yml           # GitHub Pages deployment
        └── update-scholar-metrics.yml # Auto-update metrics
```

## 🛠️ Technologies

- **Frontend**: HTML5, CSS3 (Custom), Vanilla JavaScript
- **Forms**: Formspree
- **Deployment**: GitHub Pages / Vercel
- **Automation**: GitHub Actions
- **Theme**: Custom academic design with dark/light mode

## 📝 Updating Content

### Announcements
Edit `data/announcements.json` to post news for students and fellow researchers. Each entry looks like:

```json
{
  "date": "2026-07-20",
  "tag": "Students",
  "title": "Office hours for the new semester",
  "body": "Details of the announcement go here.",
  "link": "https://optional-link.example.com",
  "pinned": true
}
```

- `date` must be `YYYY-MM-DD`; newest announcements appear first
- `tag` is a short label shown as a pill (e.g. "Students", "Research", "Event")
- `link` is optional — leave `""` to hide the Read more link
- `pinned: true` keeps an announcement at the top
- Announcements from the last 14 days automatically get a pulsing NEW badge

### Course materials
Course files appear as download links under each course card in the Teaching section,
grouped into Theory materials and Lab materials.
Everything you add here is public: anyone can download it.

1. Upload the file into the course's folder on GitHub: open `materials/3372` (Object-Oriented
   Programming) or `materials/3534` (DevOps and System Administration), then
   **Add file → Upload files**. The GitHub website accepts files up to 25 MB.
2. Add one entry for it to `data/materials.json`:

```json
[
  { "course": "3372", "section": "theory", "title": "Lecture 1 - Introduction", "link": "materials/3372/Lecture 1 - Introduction.pdf" },
  { "course": "3372", "section": "lab", "title": "Week 1 Lab: Eclipse setup", "link": "materials/3372/CCS3372_Lab_Week01_Handout.pdf" },
  { "course": "3534", "section": "theory", "title": "Course page on Blackboard", "link": "https://example.edu/course/3534" }
]
```

- `course` is the course number, matching the card it should appear under
- `section` is `"theory"` or `"lab"`, which puts the file under Theory materials or Lab materials
  (an entry without one appears under Other materials)
- The DevOps card (3534) has no lab sections, so it hides the empty Lab materials group; it
  appears again as soon as a `"lab"` entry is added for that course
- `link` is the uploaded file's path (spaces in file names are fine) or a full `https://` web address
- `title` is optional; without it the file name is shown
- Separate entries with commas, and no comma after the last one
- Files appear in the order they are listed

### Publications
Edit `data/publications.json` with new publications following the existing format.

### Metrics
Metrics update automatically via GitHub Actions, or edit `data/metrics.json` manually.

### Personal Information
Edit `index.html` to update bio, education, research areas, and contact information.

## 📄 License

© 2026 Ahmed Alrehaili. All rights reserved.
