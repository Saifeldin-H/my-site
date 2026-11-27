# my-site

Personal site + Markdown blog, built with [Eleventy](https://www.11ty.dev/) and hosted free on GitHub Pages.
Every push to `main` rebuilds and publishes the site.

## Add a post

1. Create `src/blog/posts/YYYY-MM-DD-some-slug.md`:

   ```md
   ---
   title: My post title
   description: Optional one-liner for search/social previews.
   ---

   Write Markdown here.
   ```

2. Commit and push to `main` (or edit/create the file directly on github.com). It's live in ~1 minute.

The date comes from the filename; the URL is `/blog/some-slug/`. Add `draft: true` to the front matter to keep a post unpublished.

## Edit the rest

| What | Where |
|---|---|
| Front page text | `src/index.njk` |
| Site title / description | `src/_data/site.json` |
| Page shell (header, nav, footer) | `src/_includes/base.njk` |
| Styles | `src/css/style.css` |

Static files (images etc.): put them in `src/css/` or add another folder with `eleventyConfig.addPassthroughCopy(...)` in `eleventy.config.js`.

## Run locally

```sh
npm install
npm start        # http://localhost:8080, live reload
```

## One-time setup: enable GitHub Pages

Repo **Settings → Pages → Build and deployment → Source: GitHub Actions**. Then push to `main` (or run the workflow from the Actions tab). The site will be at `https://<username>.github.io/my-site/`.

Custom domain: add it under Settings → Pages. Links adjust automatically.
