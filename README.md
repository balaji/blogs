# Balaji's Blog (`blogs.balaji.dev`)

Long-form writing on software, books, games, and life — built with Jekyll, hosted on GitHub Pages, and editable in the browser via [Pages CMS](https://pagescms.org/).

## Local Preview

```bash
bundle install
bundle exec jekyll serve
```

Then open `http://localhost:4000`.

## Deploying to GitHub Pages

1. Create a new public GitHub repository (for example `balaji/blogs`).
2. Commit and push this repository:
   ```bash
   git add .
   git commit -m "Initial blog setup"
   git remote add origin git@github.com:balaji/blogs.git
   git push -u origin main
   ```
3. In the repository's **Settings → Pages**:
   - Set **Build and deployment → Source** to **GitHub Actions**.
   - Under **Custom domain**, enter `blogs.balaji.dev` and save.
4. In your DNS provider for `balaji.dev`, add a `CNAME` record:
   - **Name:** `blogs`
   - **Target:** `balaji.github.io`
5. Once DNS propagates and GitHub provisions the certificate, enable **Enforce HTTPS** in **Settings → Pages**.

## Writing in the Browser with Pages CMS

This repo includes a [`.pages.yml`](.pages.yml) configuration for Pages CMS:

1. Go to [app.pagescms.org](https://app.pagescms.org/) and sign in with GitHub.
2. Select the `balaji/blogs` repository (branch `main`).
3. Create or edit posts under **Blog Posts** — saving commits directly to `_posts/` and uploads images to `assets/img/`, triggering automatic deployment via GitHub Actions.
