# Engineering Study Planner
A static, responsive study calendar for 1 December 2026 – 28 February 2027. No dependencies, accounts or server required.

## Run locally
Open `index.html` in your browser, or run `python -m http.server 8000` in this folder and visit `http://localhost:8000`.

## Publish to GitHub Pages
1. Create a new public repository on GitHub, e.g. `engineering-study-planner`.
2. Upload `index.html`, `style.css`, `app.js` and this README to the root of the repository.
3. Open Settings > Pages. Under Build and deployment, select Deploy from a branch, then `main` and `/ (root)`, and save.
4. GitHub will display the published URL in Pages settings when deployment completes.

## Features
- Three-month calendar and daily study and exercise checklists
- 13-week curriculum, Sunday recovery, six-hour study days
- Local browser progress tracking, JSON backup and restore
- Responsive mobile and desktop layout

Progress is local to the browser and origin. It does not sync across devices; use export/import to transfer it. The schedule is fixed in the source code. The actual holiday totals are 462 study hours and 77 workout hours. Individual subject totals are maths 154, physics 128, computer science 103, applied maths 77.
