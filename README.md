# MIT Robotics Academy - GitHub Pages Deployment

## What This Is

A fully interactive, multi-course robotics learning platform featuring MIT's legendary 2.12 Introduction to Robotics course (Fall 2005).

## Features

- **8 Problem Sets** with 29+ REAL MIT questions - auto-graded with instant feedback
- **4 Exams** with timed interface, countdown timer, and performance analytics
- **7 Interactive Simulations** - Forward/Inverse Kinematics, Jacobian, Path Planning, PID Control, Dynamics, Force Control, Mobile Robot
- **8 Complete Chapters** with real course text, formulas, and learning objectives
- **Auto-grading** - Numerical answers checked with tolerance, hint system, solutions
- **Progress tracking** via localStorage
- **KaTeX math rendering** for professional formulas
- **GSAP scroll animations**
- **Responsive design** (mobile/tablet/desktop)

## File Structure

```
dist/
  index.html          # Main entry point (SPA)
  404.html            # SPA fallback for GitHub Pages
  README.md           # This file
  assets/             # Bundled JS, CSS, and KaTeX fonts
    index-*.js        # Main JavaScript bundle (~1.3MB)
    index-*.css       # Main CSS bundle (~128KB)
    KaTeX_*           # Math font files
  *.png               # Course images
```

## How to Deploy to GitHub Pages

### Option 1: Root Domain (username.github.io)

1. Create a repo named `username.github.io`
2. Copy ALL files from this `dist/` folder to the repo root
3. Commit and push to `main` branch
4. Site goes live at `https://username.github.io`

### Option 2: Project Page (username.github.io/repo-name)

1. Create any repo on GitHub
2. Copy ALL files from this `dist/` folder to the repo
3. Push to `gh-pages` branch:
   ```bash
   git checkout -b gh-pages
   git add .
   git commit -m "Deploy MIT Robotics Academy"
   git push origin gh-pages
   ```
4. Go to repo Settings > Pages > Source > Deploy from a branch > Select `gh-pages`
5. Site goes live at `https://username.github.io/repo-name`

### Option 3: GitHub Actions (Auto-Deploy)

Add `.github/workflows/deploy.yml` to your source repo:

```yaml
name: Deploy to GitHub Pages
on:
  push:
    branches: [main]
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm ci
      - run: npm run build
      - name: Deploy
        uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./dist
```

## Important Notes

- Uses **HashRouter** (`/#/route`) for client-side routing - works on any static host
- `404.html` is a copy of `index.html` - ensures direct URL access works on GitHub Pages
- All course content is self-contained - no API dependencies
- Progress and grades saved to browser localStorage
- Fonts loaded from Google Fonts CDN

## License

Course content from MIT OpenCourseWare (CC BY-NC-SA 4.0). Platform code is original work.
