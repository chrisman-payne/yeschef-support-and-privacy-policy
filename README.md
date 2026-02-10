# YesChef — Support & Privacy Pages

Static HTML pages for the YesChef iOS app, hosted via GitHub Pages.

## Pages

| Page | Path | Description |
|------|------|-------------|
| Landing | `/` | Links to Support and Privacy |
| Support | `/support/` | Contact info, FAQ, troubleshooting |
| Privacy Policy | `/privacy/` | Full privacy policy for App Store compliance |

## Deploying to GitHub Pages

### 1. Create a new public repository

Create a new **public** repository on GitHub (e.g., `yeschef-pages`).

> GitHub Free only serves Pages from **public** repos. Your app source code stays in your private repo — this repo only contains these static pages.

### 2. Push these files

```bash
cd yeschef-pages
git init
git add .
git commit -m "Add support and privacy pages"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

### 3. Enable GitHub Pages

1. Go to your repo on GitHub → **Settings**
2. Left sidebar → **Pages**
3. Under **Build and deployment**:
   - **Source**: Deploy from a branch
   - **Branch**: `main`
   - **Folder**: `/ (root)`
4. Click **Save**

GitHub will publish your site within a few minutes.

### 4. Your URLs

Once deployed, your pages will be available at:

- **Support**: `https://<your-username>.github.io/<repo-name>/support/`
- **Privacy**: `https://<your-username>.github.io/<repo-name>/privacy/`

Paste these URLs into **App Store Connect** under your app's metadata:

- **Support URL** → the `/support/` URL
- **Privacy Policy URL** → the `/privacy/` URL

### 5. Optional: Custom domain

If you own a domain (e.g., `yeschef.app`), you can configure it in the Pages settings to serve these pages at `https://yeschef.app/support/` and `https://yeschef.app/privacy/` instead.

## Updating

Edit the HTML files, commit, and push. GitHub Pages will automatically rebuild and deploy within seconds.

## Contact

Support email: yeschefsupport@proton.me
