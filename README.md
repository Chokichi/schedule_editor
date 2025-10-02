Schedule Viewer
===============

Static single-page schedule visualizer/editor.

Files
-----
- `index.html`: redirect to `science_schedule_editor.html` so hosts serve the app at `/`.
- `science_schedule_editor.html`: main app.

Deploy (GitHub → Cloudflare Pages)
---------------------------------
1. Create a new GitHub repo and push this folder (see commands below).
2. In Cloudflare Dashboard → Pages → Create a project → Connect to GitHub.
3. Select your repo.
4. Build settings:
   - Framework preset: None
   - Build command: (empty)
   - Output directory: `/` (root)
5. Deploy. Attach a custom domain if desired.

Deploy (GitHub Pages quick test)
--------------------------------
- Settings → Pages → Deploy from branch → `main` → `/`.

Create and push repo
--------------------
```bash
cd "/Users/jkawagoe/Scripts/Schedule Viewer"

git init
git add index.html science_schedule_editor.html README.md
git commit -m "Initial import"

# Create repo on GitHub first (or use gh cli)
# gh repo create jkawagoe/schedule-viewer --public --source=. --remote=origin --push

git branch -M main
git remote add origin https://github.com/<your-username>/<repo>.git
git push -u origin main
```

Notes
-----
- App is fully client-side; no server needed.
- Uses localStorage for persistence; remains compatible with static hosting.
- CSV export/import works in-browser.

