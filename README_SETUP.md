# MSA Futuristic GitHub Profile — Setup, Deployment & Troubleshooting Guide

This guide walks you through uploading your **`MDSALIKAMIR`** profile repository, enabling the automated Contribution Snake workflow, handling GitHub Actions permissions, updating placeholders, and switching to fallback stats engines if needed.

---

## 1. Repository Structure

```text
MDSALIKAMIR/
├── README.md
├── README_SETUP.md
├── .github/
│   └── workflows/
│       └── snake.yml
└── assets/
    ├── hero-banner.svg
    ├── about-dashboard.svg
    ├── tech-stack.svg
    ├── section-divider.svg
    ├── system-status.svg
    ├── footer-banner.svg
    └── project-graphics/
        ├── 01-3d-portfolio.svg
        ├── 02-devops-project.svg
        ├── 03-ai-weather-dashboard.svg
        ├── 04-ai-graphical-calculator.svg
        ├── 05-careermatch-ai.svg
        ├── 06-data-science-assignment.svg
        └── 07-bazario-ecommerce.svg
```

---

## 2. Step-by-Step Upload Instructions

### Step 1: Create Your Special Profile Repository
1. Go to [https://github.com/new](https://github.com/new).
2. Set **Repository name** to **`MDSALIKAMIR`** (must match your GitHub username **exact spelling & casing**).
3. GitHub will show a green notice confirming it is a special profile repository.
4. Set visibility to **Public** (private profile repositories do not render on your public GitHub profile).
5. Leave **Add a README file** unchecked (you are uploading your own), then click **Create repository**.

### Step 2: Push Files via Git CLI (Recommended)
Extract `MDSALIKAMIR.zip`, open PowerShell or Terminal inside the extracted `MDSALIKAMIR/` folder, and run:

```bash
git init
git branch -M main
git add .
git commit -m "feat: launch MSA futuristic GitHub profile command center"
git remote add origin https://github.com/MDSALIKAMIR/MDSALIKAMIR.git
git push -u origin main
```

> **Note if the repo already exists:** Clone your existing `MDSALIKAMIR` repo first, copy all files from the extracted `MDSALIKAMIR/` folder into it (replacing `README.md`), then run `git add .`, `git commit -m "feat: upgrade to futuristic profile"`, and `git push origin main`.

### Alternative: Upload via GitHub Web UI
> Note: GitHub's web uploader sometimes skips hidden folders starting with a dot (`.github`). If you upload via browser, upload `README.md`, `README_SETUP.md`, and `assets/` first, then click **Add file -> Create new file**, type `.github/workflows/snake.yml`, and paste the contents of `snake.yml`.

---

## 3. Enabling the Contribution Snake Workflow

The workflow at `.github/workflows/snake.yml` uses **`Platane/snk/svg-only@v3`** and **`crazy-max/ghaction-github-pages@v4`** to generate both dark-mode and light-mode cyber-themed snake SVGs every day at `00:00 UTC` (and whenever triggered manually).

### A. Configure Repository Permissions (Required)
1. Open your repository: `https://github.com/MDSALIKAMIR/MDSALIKAMIR`
2. Go to **Settings -> Actions -> General**.
3. Under **Actions permissions**, select **Allow all actions and reusable workflows**.
4. Scroll to **Workflow permissions** and select **Read and write permissions**.
5. Click **Save**.

*(The workflow file also declares `permissions: contents: write` explicitly, which allows `GITHUB_TOKEN` to create and push to the `output` branch safely.)*

### B. Run the Workflow Manually for the First Time
Until the workflow completes its first run, the `output` branch does not exist yet and the snake image in `README.md` will appear blank.

1. Click the **Actions** tab in your `MDSALIKAMIR` repository.
2. Select **Generate Contribution Snake** in the left sidebar.
3. Click **Run workflow** -> choose branch **`main`** -> click **Run workflow**.
4. Wait ~30–60 seconds for the green checkmark.

### C. How Branch Publishing Works
- Your source code stays clean on **`main`**.
- The action generates two SVGs into a temporary `dist/` folder:
  - `dist/github-contribution-grid-snake-dark.svg` (cyber neon cyan/purple dark palette)
  - `dist/github-contribution-grid-snake.svg` (electric blue/purple light palette)
- `crazy-max/ghaction-github-pages@v4` publishes ONLY `dist/` onto a separate orphan branch named **`output`**, preventing daily automated commits from cluttering your `main` commit history.
- `README.md` uses GitHub's native `<picture>` tag (`prefers-color-scheme: dark` / `light`) pointing to `https://raw.githubusercontent.com/MDSALIKAMIR/MDSALIKAMIR/output/...`.

---

## 4. Troubleshooting Guide

### Problem 1: Snake Image Shows a Broken Icon
- **Cause 1:** The workflow has not run yet, so the `output` branch does not exist.
  - **Fix:** Run **Generate Contribution Snake** manually under the **Actions** tab.
- **Cause 2:** Repository name casing mismatch.
  - **Fix:** Verify the raw URL in `README.md` matches your exact GitHub username (`MDSALIKAMIR/MDSALIKAMIR`).

### Problem 2: Workflow Fails with `403` / `Permission to ... denied to github-actions[bot]`
- **Cause:** Repository Actions permissions are restricted to read-only.
- **Fix:** Go to **Settings -> Actions -> General -> Workflow permissions**, switch to **Read and write permissions**, save, and re-run the workflow.

### Problem 3: Workflow Shows `Not Found` or Empty Contributions
- **Cause:** Your GitHub contribution graph has no public activity yet or private contributions are hidden.
- **Fix:** Go to your GitHub Profile -> **Contribution settings** (above your calendar) -> enable **Private contributions** if you want private commit counts reflected on your public graph.

### Problem 4: External Stats Cards Load Slowly or Hit Rate Limits
Public hosted stats services occasionally experience traffic spikes or GitHub Camo caching delays. Here are verified drop-in fallback options:

1. **GitHub Stats & Languages Fallback (Zero-Rate-Limit via GitHub Profile Summary Cards):**
   Replace the `github-stats-extended.vercel.app` image URLs with:
   ```markdown
   ![Stats](https://github-profile-summary-cards.vercel.app/api/cards/stats?username=MDSALIKAMIR&bg_color=050816&title_color=00F0FF&text_color=E2E8F0&border_color=1E3A8A&icon_color=A855F7&animation=load)
   ![Repos per Language](https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=MDSALIKAMIR&bg_color=050816&title_color=00F0FF&text_color=E2E8F0&border_color=1E3A8A&animation=load)
   ```
2. **Self-Hosted Zero-Downtime Option (Recommended Long-Term):**
   - Fork `stats-organization/github-stats-extended` or `DenverCoder1/github-readme-streak-stats` and deploy on your free Vercel account with your own GitHub Personal Access Token (`PAT_1` / `TOKEN`).
   - Swap the domain in `README.md` to your Vercel deployment URL.
3. **Force Refresh GitHub Image Cache:**
   GitHub proxies external images through `camo.githubusercontent.com`. If an updated SVG or stat card looks stale, append `&v=2` to the image URL or wait ~10–15 minutes for cache expiration.

---

## 5. Updating Placeholders When Ready

### A. Project 7 — Bazario E-commerce
Once your Bazario repository is public (and/or deployed live):
1. Open `README.md` and search for `PUBLIC_REPO-PENDING_VERIFICATION`.
2. Replace the placeholder badge with linked buttons:
   ```html
   <a href="https://github.com/MDSALIKAMIR/YOUR_VERIFIED_BAZARIO_REPO" target="_blank" rel="noopener noreferrer">
     <img src="https://img.shields.io/badge/SOURCE_CODE-GITHUB-A855F7?style=for-the-badge&logo=github&logoColor=C084FC&labelColor=090F24" alt="Bazario Source Code" />
   </a>
   ```
3. Optionally update the status text in `assets/project-graphics/07-bazario-ecommerce.svg` (`PUBLIC REPO PENDING` -> `LIVE PROJECT`).

### B. Adding a Verified Email Later (Optional)
Email was intentionally omitted so no unverified address is published. To add one later under **Connect & Transmission Channels** in `README.md`:
```html
<a href="mailto:YOUR_VERIFIED_EMAIL@example.com">
  <img src="https://img.shields.io/badge/EMAIL-CONTACT-00F0FF?style=for-the-badge&logo=gmail&logoColor=00F0FF&labelColor=090F24" alt="Email" />
</a>
```
