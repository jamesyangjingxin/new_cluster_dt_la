# News Cluster App — GitHub Pages Deployment

This is a self-contained static frontend for the News Cluster app. It calls backends hosted on Render.com and requires no build step.

---

## Files

| File | Purpose |
|------|---------|
| `index.html` | The entire app — HTML, CSS, and JS all in one file |
| `CNAME` | Tells GitHub Pages to serve on your custom domain |
| `README.md` | This file |

---

## Step-by-Step Deployment

### 1. Create a GitHub repository

1. Go to [github.com](https://github.com) and sign in.
2. Click **New repository**.
3. Name it anything (e.g., `news-cluster-app`).
4. Set it to **Public**.
5. Do **not** initialise with a README (you're uploading your own files).
6. Click **Create repository**.

### 2. Upload the files

**Option A — via GitHub web UI (easiest):**
1. Open your new repo on GitHub.
2. Click **Add file → Upload files**.
3. Drag and drop `index.html`, `CNAME`, and `README.md`.
4. Click **Commit changes**.

**Option B — via Git (command line):**
```bash
git init
git add .
git commit -m "Initial deploy"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```

### 3. Enable GitHub Pages

1. In your repo, go to **Settings → Pages** (left sidebar).
2. Under **Source**, select **Deploy from a branch**.
3. Choose branch: `main`, folder: `/ (root)`.
4. Click **Save**.

GitHub will show a green banner with your default URL:
`https://YOUR_USERNAME.github.io/YOUR_REPO/`

---

## Setting Up Your Custom Domain

### Step A — Edit the CNAME file
Replace the placeholder in `CNAME` with your actual domain:
```
yourcustomdomain.com
```
Use the bare domain (no `https://`). Commit the change.

### Step B — Add the domain in GitHub Pages settings
1. Go to **Settings → Pages**.
2. Under **Custom domain**, type your domain and click **Save**.
3. Check **Enforce HTTPS** once it appears (may take a few minutes).

### Step C — Point your DNS to GitHub

Log in to your domain registrar (GoDaddy, Namecheap, Cloudflare, etc.) and add these DNS records:

**If using the bare/apex domain (e.g., `example.com`):**

Add 4 × **A records** pointing to GitHub's IPs:

| Type | Host | Value |
|------|------|-------|
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |

**If using a subdomain (e.g., `app.example.com`):**

Add 1 × **CNAME record**:

| Type | Host | Value |
|------|------|-------|
| CNAME | `app` | `YOUR_USERNAME.github.io` |

> DNS propagation can take 10 minutes to a few hours. GitHub will automatically provision an HTTPS certificate via Let's Encrypt once DNS is verified.

---

## Updating the App

Whenever you update `index.html` and push/upload to GitHub, the site re-deploys automatically within ~30 seconds.

---

## Backends

The app talks to two Render.com services hardcoded in `index.html`:

- `https://news-cluster-7u1x.onrender.com` — cluster results API
- `https://news-analysis-la.onrender.com` — analysis generation API

No changes needed unless those URLs change.
