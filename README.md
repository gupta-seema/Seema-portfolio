# Seema Gupta – Portfolio

A professional portfolio showcasing cybersecurity and software engineering experience, projects, and skills.

## Deployment

### Option 1: Netlify (Recommended – Easiest)

1. Go to [netlify.com](https://netlify.com) and sign up/login
2. Drag and drop the `portfolio` folder onto the Netlify deploy area
3. Your site will be live at a URL like `random-name.netlify.app`
4. You can add a custom domain in Site settings

### Option 2: Vercel

1. Go to [vercel.com](https://vercel.com) and sign up
2. Import your project or use the Vercel CLI: `npx vercel` from this folder
3. Point the project root to the `portfolio` directory

### Option 3: GitHub Pages

1. Create a new repository (e.g. `seemagupta.github.io` for a custom domain, or `portfolio`)
2. Copy these files into the repo root: `index.html`, `styles.css`, `script.js`
3. Go to Repository → Settings → Pages
4. Under "Source", select your main branch and `/ (root)` folder
5. Your site will be at `https://yourusername.github.io/repository-name/`

### Option 4: Preview Locally

```bash
cd portfolio
python3 -m http.server 8000
```

Then open http://localhost:8000 in your browser.
