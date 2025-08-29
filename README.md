# Fit Club

A simple **React** single‑page app scaffolded with **Create React App (CRA)**. Use this repo as a starting point for a fitness/health landing site or dashboard.


---

## ✨ Features (starter)

* React app bootstrapped with Create React App
* Plain CSS styling (no build step beyond CRA)
* Ready for local development and static hosting (GitHub Pages, Netlify, Vercel)

---

## 🗂️ Project structure

```
Fit-Club/
├─ public/                 # Static assets, index.html
├─ src/                    # React source code (components, styles)
├─ package.json            # Scripts & dependencies
└─ README.md               # You are here
```

---

## 🚀 Getting started

### Prerequisites

* **Node.js 18+** (recommended) and **npm**
* Optional: **nvm** for managing Node versions

### Install & run

```bash
# clone your repo
git clone https://github.com/KonstantinosNikas/Fit-Club.git
cd Fit-Club

# install deps
npm install

# start dev server
npm start
# → http://localhost:3000
```

### Build for production

```bash
npm run build
# outputs optimized static files in ./build
```

### Test (if tests are added)

```bash
npm test
```

---

## 🧱 Environment variables (optional)

Use a `.env` file with variables prefixed by `REACT_APP_`, e.g.:

```
REACT_APP_API_BASE=https://api.example.com
```

Restart the dev server after changing `.env`.

---

## 🌐 Deploy

### GitHub Pages (simple static hosting)

1. Add homepage in `package.json` (replace `<user>`):

   ```json
   {
     "homepage": "https://<user>.github.io/Fit-Club"
   }
   ```
2. Install gh‑pages and add scripts:

   ```bash
   npm i -D gh-pages
   ```

   `package.json` scripts:

   ```json
   {
     "predeploy": "npm run build",
     "deploy": "gh-pages -d build"
   }
   ```
3. Deploy:

   ```bash
   npm run deploy
   ```

### Netlify / Vercel

* **Build command:** `npm run build`
* **Publish directory:** `build`

---

## 🧩 Suggested folders & conventions

* `src/components/` – reusable UI pieces
* `src/pages/` – top‑level views (Home, About, Classes, Contact)
* `src/assets/` – images, icons, fonts
* `src/styles/` – global styles, variables
* Use **functional components** & **hooks**; keep components small and focused

---

## 🧪 Manual checklist

* [ ] Mobile layout works (≤ 375px)
* [ ] Lighthouse score ≥ 90 (PWA optional)
* [ ] Images optimized (`<img width/height>` or CSS aspect‑ratio)
* [ ] No console errors/warnings

---

## 🛣️ Roadmap ideas

* Navigation bar & responsive hero section
* Sections: Services / Classes / Trainers / Pricing / Contact
* Contact form with validation
* Theme switch (light/dark)
* Deploy to GitHub Pages with a custom domain

---

## 🤝 Contributing

1. Create a feature branch: `git checkout -b feature/your-feature`
2. Commit: `git commit -m "feat: add trainers section"`
3. Push & open a PR.

---

## 📜 License

No license file is present. Consider adding **MIT** (`LICENSE`) if you want others to use your code.

---

## 📸 Screenshots (placeholders)

Add screenshots under `docs/images/` and reference them here once available.
