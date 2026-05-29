# Macs Career Framework

A modern, interactive career development platform built for Macs — helping employees and managers navigate growth, understand expectations, and have better career conversations.

---

## ✨ Features

### For Employees
- **Framework Explorer** — Browse all Leadership (Grades 1–8) and Specialist (Grades 1–5) competencies
- **Career Coach** — AI-powered coaching assistant for personalised development advice
- **Goal Setting** — Learning focus areas, development projects, and self-reflection prompts per grade
- **Career Path** — Visual roadmap of the full progression journey

### For Managers
- **Manager Toolkit** — Guided coaching prompts for career conversations, performance discussions, and 1:1s
- **Readiness Signals** — Green/amber/red guide for assessing progression readiness
- **Development Plan Builder** — Printable structured template for co-creating development plans

### Platform Features
- ⚖️ **Level Comparison** — Side-by-side view of any two grades across all competencies
- 🔍 **Smart Search** — Search any behaviour or competency across the full framework
- 🌙 **Dark Mode** — Comfortable viewing in any environment
- 📱 **Mobile Responsive** — Works on phones, tablets, and desktops
- 🤖 **AI Coach** — Powered by Claude (Anthropic), contextualised to your grade and track

---

## 🚀 Quick Start

### Option 1: Open Directly
Simply open `index.html` in any modern browser. No build step required.

### Option 2: Local Server
```bash
# Python
python3 -m http.server 8080

# Node.js
npx serve .
```
Then visit `http://localhost:8080`

---

## 📦 Deploy to GitHub Pages

### Step 1 — Create a GitHub Repository
```bash
git init
git add .
git commit -m "Initial commit: Macs Career Framework"
git branch -M main
git remote add origin https://github.com/YOUR_ORG/macs-career-framework.git
git push -u origin main
```

### Step 2 — Enable GitHub Pages
1. Go to your repository on GitHub
2. Click **Settings** → **Pages**
3. Under **Source**, select `main` branch and `/ (root)` folder
4. Click **Save**

Your site will be live at:
```
https://YOUR_ORG.github.io/macs-career-framework/
```

### Step 3 — Update (future changes)
```bash
git add .
git commit -m "Update framework content"
git push
```
GitHub Pages will automatically redeploy within ~2 minutes.

---

## 🏗 Project Structure

```
macs-career-framework/
├── index.html          # Complete application (single file)
└── README.md           # This file
```

The entire application is a single `index.html` file — this makes it:
- ✅ Instantly deployable to GitHub Pages, Netlify, Vercel, or any static host
- ✅ Easy to maintain — edit one file
- ✅ No build tools or dependencies required
- ✅ Works offline once loaded

---

## ✏️ Customising the Framework

All framework data is embedded in the `<script>` section of `index.html`, in the `D` constant (around line 180).

### Framework Structure
```javascript
const D = {
  leadership: {
    trackName: "Leadership Track",
    levels: [
      {
        grade: 1,
        title: "Lead Myself (Developing)",
        category: "Professional & Administrative",
        summary: "...",
        competencies: {
          businessResults: {
            title: "Business Results",
            tl: "Tagline / principle statement",
            b: [
              "Behaviour 1",
              "Behaviour 2",
              // ...
            ]
          },
          // peopleDevelopment, operationalExcellence, leadership, relationships, growthAndInnovation
        },
        di: [
          "Development indicator 1",
          // Signs you need to develop further at this level
        ],
        note: "Optional footnote (optional field)"
      },
      // grades 2–8...
    ]
  },
  specialist: {
    // Same structure, grades 1–5
  }
};
```

### Adding / Editing Content
1. Open `index.html` in a text editor
2. Find the `const D={` declaration
3. Edit the behaviours, titles, summaries, or development indicators
4. Save and reload in browser

---

## 🤖 AI Coach Configuration

The Career Coach uses the **Anthropic Claude API**. By default it works via the Claude.ai artifact API endpoint.

To use with your own API key (for self-hosted deployments):

1. Find the `sendChat()` function in `index.html`
2. Add your API key to the request headers:
```javascript
headers: {
  'Content-Type': 'application/json',
  'x-api-key': 'YOUR_API_KEY_HERE',
  'anthropic-version': '2023-06-01'
}
```

> **Note:** Never expose API keys in public repositories. For production, proxy requests through a simple backend function.

If the API is unavailable, the coach falls back to intelligent pre-built responses based on the framework content.

---

## 🎨 Theming

The app uses CSS custom properties for theming. To customise colours, find the `:root` block near the top of the `<style>` section:

```css
:root {
  --leadership: #2d6a4f;    /* Green — leadership track accent */
  --specialist: #5b4ba0;    /* Purple — specialist track accent */
  --accent: #2d6a4f;        /* Primary action colour */
  /* ... */
}
```

---

## 📱 Browser Support

| Browser | Support |
|---------|---------|
| Chrome 90+ | ✅ Full |
| Firefox 88+ | ✅ Full |
| Safari 14+ | ✅ Full |
| Edge 90+ | ✅ Full |
| Mobile (iOS/Android) | ✅ Full |

---

## 📄 Licence

Internal use — Macs People Team. Not for external distribution.

---

*Built with care for the Macs team. Questions? Contact the People Team.*
