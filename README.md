# Vaishnavi Kankarej — Portfolio Website

A clean, modern, responsive personal portfolio built with pure HTML, CSS, and JavaScript.

## 🗂 File Structure

```
portfolio/
├── index.html       # Main HTML file
├── style.css        # All styles (responsive + dark/light mode)
├── script.js        # Animations, interactivity, scroll effects
└── resume.pdf       # ← Add your resume PDF here
```

## 🚀 Deploy on GitHub Pages (Free)

### Step 1 — Create a GitHub Repository
1. Go to [github.com](https://github.com) and log in
2. Click **"New repository"**
3. Name it: `portfolio` (or `yourusername.github.io` for a root domain)
4. Set it to **Public**
5. Click **"Create repository"**

### Step 2 — Upload Your Files
**Option A — Via GitHub Web UI:**
1. Open your new repository
2. Click **"Add file" → "Upload files"**
3. Drag and drop: `index.html`, `style.css`, `script.js`, and your `resume.pdf`
4. Click **"Commit changes"**

**Option B — Via Git CLI:**
```bash
git init
git add .
git commit -m "Initial portfolio commit"
git branch -M main
git remote add origin https://github.com/yourusername/portfolio.git
git push -u origin main
```

### Step 3 — Enable GitHub Pages
1. In your repository, click **"Settings"**
2. Scroll to **"Pages"** in the left sidebar
3. Under **"Source"**, select **"Deploy from a branch"**
4. Choose **"main"** branch → **"/ (root)"**
5. Click **"Save"**

### Step 4 — Access Your Live Site
After 1–2 minutes, your portfolio will be live at:
```
https://yourusername.github.io/portfolio/
```

## ✏️ Customization

- **LinkedIn/GitHub links** — Search for `href="https://linkedin.com"` and `href="https://github.com"` in `index.html` and replace with your actual profile URLs
- **Resume** — Place your `resume.pdf` in the same folder as `index.html`
- **Project links** — Update the `href="#"` in each project card's footer with your actual GitHub/demo URLs
- **Phone number** — Replace `+91-XXXXXXXXXX` if you want to display it

## ✨ Features
- Dark / Light mode toggle (persists via localStorage)
- Scroll-triggered fade-in animations
- Typing animation in hero section
- 3D tilt effect on project cards
- Cursor glow effect (desktop)
- Sticky navbar with active section highlighting
- Fully responsive (mobile + tablet + desktop)
- No paid libraries — only Google Fonts + Font Awesome (free CDN)
