# Publish Guide — GitHub Repository (step-by-step)

## Option A — Web upload (no git required)
1. Log in to GitHub.
2. Click **+** (top-right) → **New repository**.
3. Repository name (suggested): `nema-medbot-miky-axelera-challenge`
4. Visibility: **Public** (recommended for the challenge).
5. Click **Create repository**.
6. In the empty repo page: **Add file → Upload files**
7. Upload the **contents** of this folder (not the zip): drag & drop everything.
8. Write commit message: `Initial submission materials` → **Commit changes**.

## Option B — Git command line
1. Create a new repo on GitHub (same steps as above) and copy the HTTPS URL.
2. On your PC:
   - unzip this folder
   - open Terminal inside the folder
3. Run:
```bash
git init
git add .
git commit -m "Initial submission materials"
git branch -M main
git remote add origin https://github.com/<USER>/<REPO>.git
git push -u origin main
```

## After publishing
- Copy the GitHub repo link and paste it into:
  - `COMMUNITY_POST.md`
  - your Axelera Community final post
- Keep proprietary assets out of this repo (see `docs/PUBLIC_VS_PROPRIETARY.md`).
