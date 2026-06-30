# Esurio — Landing Page

Static landing page for the Esurio intermittent fasting app, ready to serve on GitHub Pages.

## Files

- `index.html` — the full landing page (hero, features, privacy policy, support). Single file, no build step, no dependencies beyond Google Fonts.
- `.nojekyll` — tells GitHub Pages to serve files as-is (skips Jekyll processing).

## Deploy to GitHub Pages

1. Create a new GitHub repository (e.g. `esurio-site`).
2. Push the contents of this folder to the `main` branch:

   ```bash
   cd esurio-site
   git init
   git add .
   git commit -m "Esurio landing page"
   git branch -M main
   git remote add origin https://github.com/<your-username>/esurio-site.git
   git push -u origin main
   ```

3. In the repo, go to **Settings → Pages**.
4. Under **Build and deployment → Source**, choose **Deploy from a branch**.
5. Select branch **main**, folder **/ (root)**, then **Save**.
6. After a minute, the site is live at `https://<your-username>.github.io/esurio-site/`.

To use a custom domain, add a `CNAME` file containing your domain and configure DNS per GitHub's docs.

## Notes

This page was converted from the original design-tool export: the styles and fonts were moved into `<head>`, the design-tool wrappers and Cloudflare scripts were removed, and the obfuscated email addresses were restored to plain `mailto:` links (emanuel.miron6@gmail.com).
