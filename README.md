# Mesweda — Static Workspace

A zero-build static site for `mesweda.com`, hostable on GitHub Pages.

## Structure
```
/index.html           → redirects to login
/login.html           → access code gate
/dashboard.html       → project list
/projects.js          → EDIT THIS to add projects
/assets/css/style.css
/assets/js/auth.js
/assets/js/dashboard.js
/pages/*.html         → individual project landing pages
```

## Access code
`MESWEDA2026` — change it in `assets/js/auth.js` (constant `ACCESS_CODE`).

> Note: This is a simple client-side gate, not real authentication. Anyone who reads the JS can see the code. Do not use it to protect anything sensitive.

## Add a project
Open `projects.js` and append an object:
```js
{
  title: "New Project",
  category: "Brand",
  status: "Draft",
  description: "Short description.",
  url: "pages/new-project.html"
}
```
Then create `pages/new-project.html` (copy an existing one as a template). It will appear on the dashboard automatically.

## Deploy to GitHub Pages
1. Push these files to a repo.
2. Settings → Pages → Source: `main` / root.
3. Point `mesweda.com` (CNAME) at the GitHub Pages domain.
