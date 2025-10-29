# Sandro Jube Publications — GitHub Pages + Custom Domain

This repository hosts the publications page for **publications.sandrojube.com**.

## Deploy
1. Create a new public repo named `publications` on GitHub.
2. Upload `index.html`, `CNAME`, and `README.md` to the repository root.
3. Go to **Settings → Pages → Build and deployment**:
   - **Source**: Deploy from a branch
   - **Branch**: `main` and **/ (root)`
   - Save

## Custom Domain (publications.sandrojube.com)
1. Keep the `CNAME` file in the repo with the single line:
   ```
   publications.sandrojube.com
   ```
2. In your DNS provider (where `sandrojube.com` is registered), create the following DNS record:
   - **Type**: CNAME
   - **Name/Host**: publications
   - **Value/Target**: `<your-username>.github.io`
   - **TTL**: Auto (or 1 hour)

3. In GitHub:
   - Go to **Settings → Pages → Custom domain**, enter `publications.sandrojube.com`, and **Save**.
   - Enable **Enforce HTTPS** once the certificate is provisioned.

Your site will be live at: `https://publications.sandrojube.com/`