# Akash Maurya — Portfolio & Admin CMS

This folder is a clean, GitHub-ready package containing your live portfolio website, the separate Admin Dashboard (`/admin`), and the Node.js + SQLite backend that synchronizes both.

## Folder Structure

- `admin/` — Protected Admin Dashboard UI (`/admin` and `/admin/login`)
- `server/` — Express 5 API, authentication, SQLite database initialization/seeding, SSE live-sync, and media upload routes
- `index.html/` — Public portfolio website + `portfolio-sync.js` + starter assets
- `uploads/` — Uploaded images, logos, certificates, and resumes
- `data/` — Local SQLite database directory (`.db` files are gitignored and auto-created on startup)
- `package.json` / `package-lock.json` — Dependencies (`express`, `multer`, `dotenv`) requiring Node `>= 22.5.0`
- `.env.example` — Environment variable template (never commit your real `.env` file)

## Push to GitHub

Open PowerShell or Command Prompt inside `D:\Portfolio-Admin`:

```bash
git init
git add .
git commit -m "Initial portfolio with Admin CMS"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo-name>.git
git push -u origin main
```

## Important Hosting Note

**GitHub Pages** only serves static files and cannot run the Node.js backend, SQLite database, login authentication, or image uploads.

To deploy this repository online so `/admin` and live portfolio updates work:
1. Push `D:\Portfolio-Admin` to GitHub.
2. Connect that GitHub repository to a Node.js host (for example **Render**, **Railway**, **Fly.io**, or a VPS).
3. Configure:
   - **Node Version:** `22.5+` or `24` (already declared in `package.json` `engines`)
   - **Build Command:** `npm install`
   - **Start Command:** `npm start`
   - **Environment Variables** (from `.env.example`):
     - `NODE_ENV=production`
     - `SESSION_SECRET=<long-random-secret-at-least-16-chars>`
     - `ADMIN_USERNAME=<your-username>`
     - `ADMIN_EMAIL=<your-email>`
     - `ADMIN_PASSWORD=<strong-password>`
   - *(Optional for cloud persistence)* Attach a persistent disk/volume to `data/` and `uploads/` so database changes and uploaded files survive redeployments.

## Run Locally from This Folder

```powershell
copy .env.example .env
# Edit .env and set SESSION_SECRET and ADMIN_PASSWORD
npm.cmd install
npm.cmd start
```

Then open:
- Main Portfolio: `http://localhost:3000/`
- Admin Dashboard: `http://localhost:3000/admin`
