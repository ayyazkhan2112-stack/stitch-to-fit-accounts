# Stitch to Fit — Accounts (Ver 9)

Accounts & Expenditure System for **Stitch to Fit** — Stitching & Alteration.
A single-page web application. No server, no database, no backend: all data
lives in the browser's `localStorage` on the device that entered it.

Developed by **Ayyaz Masood Khan**.

---

## What's in this package

| File / folder | Purpose |
|---|---|
| `index.html` | The whole application (UI, logic, print reports, logo) |
| `manifest.webmanifest` | Makes it installable as an app on phone/desktop |
| `sw.js` | Service worker — lets the app open and run offline |
| `assets/` | App icons + the Stitch to Fit logo (SVG) |
| `.nojekyll` | Tells GitHub Pages to serve files as-is |
| `.github/workflows/deploy.yml` | Optional auto-deploy to GitHub Pages on every push |
| `LICENSE` | Proprietary / all rights reserved — edit if you want something else |

---

## 1. Try it locally first

Double-clicking `index.html` works, but the offline/install features need a
real web address. To preview properly:

```bash
cd stitch-to-fit-accounts
python3 -m http.server 8080
```

Then open <http://localhost:8080> in Chrome.

---

## 2. Put it on GitHub

### 2a. Create the repository

1. Sign in at <https://github.com> → **+** (top right) → **New repository**.
2. Name it `stitch-to-fit-accounts`.
3. Choose **Private** if the accounts data or branding should not be public.
   (GitHub Pages on a private repo requires a paid plan; for a free account,
   choose **Public** — see §4 for what that means in practice.)
4. Do **not** tick "Add a README" — this package already has one.
5. Click **Create repository**.

### 2b. Upload the files — the no-command-line way

On the empty repository page, click **uploading an existing file**, then drag
in everything from this folder. Two things to watch:

- Drag the **contents** of the folder, not the folder itself, so that
  `index.html` sits at the top level of the repository.
- The `.github` and `.nojekyll` items start with a dot and some file managers
  hide them. On Windows: File Explorer → View → tick "Hidden items". On Mac:
  press `Cmd + Shift + .` in Finder.

Write "Initial upload" in the commit box and click **Commit changes**.

### 2c. Upload the files — the Git way

```bash
cd stitch-to-fit-accounts
git init
git add .
git commit -m "Stitch to Fit Accounts Ver 9 — initial web package"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/stitch-to-fit-accounts.git
git push -u origin main
```

Replace `YOUR-USERNAME`. GitHub will ask for a **personal access token**, not
your password: Settings → Developer settings → Personal access tokens →
Tokens (classic) → Generate new token → tick `repo`.

---

## 3. Publish it on the web (GitHub Pages — free)

1. In the repository: **Settings** → **Pages** (left sidebar).
2. Under **Source**, choose **Deploy from a branch**.
3. Branch: `main`, folder: `/ (root)`. Click **Save**.
4. Wait 1–2 minutes, then reload the page. GitHub shows your address:

   ```
   https://YOUR-USERNAME.github.io/stitch-to-fit-accounts/
   ```

That address is live, uses HTTPS, and works on any phone or computer.

Alternatively, delete step 2–3 and let the included workflow do it: Settings →
Pages → Source → **GitHub Actions**. Every push then republishes automatically.

### Other one-click hosts

Any static host works, since there is no backend:

- **Netlify** — drag this folder onto <https://app.netlify.com/drop>. Instant URL.
- **Cloudflare Pages** / **Vercel** — connect the GitHub repo, framework
  "None", build command blank, output directory `/`.

---

## 4. Read this before you publish

**GitHub Pages sites are public even when the repository is private.** Anyone
with the link can open the app.

That is usually acceptable here, because **the app ships with no data in it**
— entries are stored only in the browser of whoever uses it, and are never
uploaded anywhere. But it does mean:

- Anyone with the URL can open a blank copy of your accounts system and see
  your branding and report layouts.
- There is no login. If you want the URL kept quiet, do not share it, and
  consider hosting on Netlify with password protection instead.

Since data lives per-browser, also note:

- Clearing browser data / "clear site storage" **erases the accounts**.
- Data does not sync between your phone and your laptop — they are separate books.
- Use the app's own **Backup / Export** function regularly and keep the file
  somewhere safe (Drive, email to yourself, USB).

---

## 5. Install it as an app on a phone

Once it is live at an `https://` address:

- **Android / Chrome** — open the link → menu (⋮) → *Install app* / *Add to
  Home screen*.
- **iPhone / Safari** — open the link → Share button → *Add to Home Screen*.

It then opens full-screen with the Stitch to Fit icon, no browser bar, and
keeps working with no internet after the first load.

---

## 6. Updating the app later

1. Replace `index.html` with the newer version (keep the two blocks marked
   `added for web deployment` — the manifest links in `<head>` and the service
   worker script before `</body>`; without them the installed app stops
   updating and stops working offline).
2. Open `sw.js` and bump the version string:
   `const CACHE_VERSION = 'stf-accounts-v9.0.2';`
   This is what forces installed copies to pick up the new build.
3. Commit and push (or re-upload). Users get a "New version available" prompt.

---

## 7. Troubleshooting

| Symptom | Fix |
|---|---|
| Page loads but no styling / charts | CDN blocked by the network — check the browser console; fonts, XLSX and Chart.js load from `cdnjs.cloudflare.com` and `fonts.googleapis.com` |
| 404 at the Pages URL | `index.html` is inside a sub-folder in the repo; move it to the root |
| Old version keeps showing | Bump `CACHE_VERSION` in `sw.js`; or in Chrome: DevTools → Application → Service Workers → *Unregister* → reload |
| No install prompt | Must be `https://` (not `file://`), and the manifest and icons must load |
| Excel export does nothing | Blocked pop-up/download, or offline on the very first load before XLSX was cached |

---

© Stitch to Fit. Developed by Ayyaz Masood Khan.
