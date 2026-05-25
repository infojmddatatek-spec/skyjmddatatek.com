# GitHub Pages Deployment Guide - skyjmddatatek.com

## Prerequisites
- A GitHub account (free): https://github.com/signup
- Git installed on your computer
- Your domain `skyjmddatatek.com` purchased from a registrar

---

## Step 1: Create a GitHub Repository

1. Go to https://github.com/new
2. Repository name: `skyjmddatatek.com` (or any name you prefer)
3. Set visibility to **Public** (required for free GitHub Pages)
4. Do NOT initialize with README (we already have files)
5. Click **Create repository**

---

## Step 2: Push Your Website Code to GitHub

Open your terminal/command prompt in the `skyjmddatatek` project folder and run:

```bash
git init
git add .
git commit -m "Initial commit - Sky JJMDDA ATEK website"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/skyjmddatatek.com.git
git push -u origin main
```

Replace `YOUR_USERNAME` with your actual GitHub username.

---

## Step 3: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click **Settings** (tab at the top)
3. In the left sidebar, click **Pages**
4. Under "Source", select:
   - Branch: `main`
   - Folder: `/ (root)`
5. Click **Save**
6. Wait 1-2 minutes — GitHub will show a green banner with your site URL:
   `https://YOUR_USERNAME.github.io/skyjmddatatek.com/`

---

## Step 4: Verify Your Site is Live

Visit `https://YOUR_USERNAME.github.io/skyjmddatatek.com/`

Your website should be live with HTTPS enabled automatically.

---

## Step 5: Connect Your Custom Domain (skyjmddatatek.com)

### 5a. Add domain in GitHub Pages settings

1. In your repo → Settings → Pages
2. Under "Custom domain", type: `www.skyjmddatatek.com`
3. Click **Save**
4. Check the box **Enforce HTTPS** (may take a few minutes to appear)

### 5b. Configure DNS at your domain registrar

Log in to your domain registrar (GoDaddy, Namecheap, Cloudflare, etc.) and add these DNS records:

**For apex domain (skyjmddatatek.com):**

| Type | Name | Value |
|------|------|-------|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |

**For www subdomain (www.skyjmddatatek.com):**

| Type | Name | Value |
|------|------|-------|
| CNAME | www | YOUR_USERNAME.github.io |

### 5c. Add CNAME file to your repository

Create a file named `CNAME` (no extension) in your project root with:

```
skyjmddatatek.com
```

Then push it:
```bash
git add CNAME
git commit -m "Add custom domain CNAME"
git push
```

---

## Step 6: Wait for DNS Propagation

- DNS changes take **15 minutes to 48 hours** to propagate globally
- You can check status at: https://dnschecker.org
- Search for `skyjmddatatek.com` and verify A records point to GitHub's IPs

---

## Step 7: Verify HTTPS

1. After DNS propagates, go back to Settings → Pages
2. The "Enforce HTTPS" checkbox should be available
3. Check it to enable free SSL certificate
4. Your site will be accessible at:
   - `https://skyjmddatatek.com`
   - `https://www.skyjmddatatek.com`

---

## Updating Your Website

Whenever you make changes to your website:

```bash
git add .
git commit -m "Description of changes"
git push
```

GitHub Pages will automatically redeploy within 1-2 minutes.

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| 404 error | Make sure `index.html` is in the root of the branch you selected |
| Custom domain not working | Verify DNS records, wait for propagation, check CNAME file |
| HTTPS not available | Wait 24 hours after DNS setup, then enable in Settings → Pages |
| CSS/JS not loading | Check file paths are relative (e.g., `css/styles.css` not `/css/styles.css`) |
| Images not showing | Ensure image files are committed and paths are correct |

---

## Cost Summary

| Item | Cost |
|------|------|
| GitHub Pages hosting | FREE |
| SSL Certificate (HTTPS) | FREE (auto-provisioned) |
| CDN | FREE (GitHub's global CDN) |
| Domain (skyjmddatatek.com) | ~₹500-800/year |
| **Total** | **~₹500-800/year** |

---

## Optional: GitHub Actions for Validation (Advanced)

If you want automated HTML validation on every push, the workflow file
is already included at `.github/workflows/deploy.yml`.
