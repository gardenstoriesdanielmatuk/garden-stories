# Garden Stories

A lightweight, editorial Jekyll publication by **Daniel Matuk**, configured for GitHub Project Pages.

- **Repository:** `gardenstoriesdanielmatuk/garden-stories`
- **Published site:** `gardenstoriesdanielmatuk.github.io/garden-stories/`

## Directory Structure

```text
garden-stories/
├── _config.yml                  # Site identity, baseurl, SEO, sitemap, and RSS config
├── _includes/
│   ├── footer.html              # Site footer with archive and RSS links
│   ├── head.html                # Meta tags, jekyll-seo-tag, jekyll-feed, stylesheet
│   ├── header.html              # Site identity and primary navigation
│   ├── related-posts.html       # Pure-Liquid related stories section
│   └── structured-data.html     # JSON-LD graph (Person, WebSite, BlogPosting, BreadcrumbList)
├── _layouts/
│   ├── default.html             # Base HTML document wrapper
│   ├── home.html                # Homepage with latest story and chronological list
│   ├── page.html                # Standard editorial page layout (About)
│   └── post.html                # Individual article layout with prev/next and related posts
├── _posts/                      # Published Markdown articles (YYYY-MM-DD-slug.md)
├── _drafts/                     # Optional local unpublished drafts
├── _templates/
│   └── article-template.md      # Reusable article template (excluded from build)
├── assets/
│   ├── css/style.css            # Editorial typography-first stylesheet
│   ├── images/favicon.svg       # Minimal monogram favicon
│   └── js/main.js               # Lightweight mobile navigation toggle
├── .github/workflows/pages.yml  # Automated GitHub Pages build and deploy workflow
├── 404.html                     # Clean 404 page (excluded from sitemap)
├── about.md                     # About Garden Stories and Daniel Matuk
├── categories.html              # Category archive (/categories/)
├── Gemfile                      # Jekyll and GitHub Pages-compatible plugins
├── index.html                   # Homepage
├── robots.txt                   # Crawl instructions and XML sitemap pointer
└── stories.html                 # Chronological archive (/stories/)
```

## 1. Upload to GitHub and Enable GitHub Pages

1. Copy all files from this folder (including the hidden `.github/` and `.gitignore` files) into your local clone of `gardenstoriesdanielmatuk/garden-stories` and push to `main`:

```bash
git add -A
git commit -m "Initial Garden Stories Jekyll site"
git push origin main
```

2. In GitHub, open **Settings > Pages** for `gardenstoriesdanielmatuk/garden-stories`.
3. Under **Build and deployment > Source**, select **GitHub Actions**.
4. The workflow in `.github/workflows/pages.yml` automatically builds and deploys the site on every push to `main`.

## 2. Local Preview on macOS (Optional)

Run the following commands from the repository root to preview the site locally:

```bash
bundle install
bundle exec jekyll serve --baseurl /garden-stories
```

Then open `localhost:4000/garden-stories/` in your browser.

## 3. Publishing a New Article

Adding a new article requires only a single Markdown file in `_posts/`.

1. Copy `_templates/article-template.md` into `_posts/` using the naming format `YYYY-MM-DD-your-article-slug.md`:

```bash
cp _templates/article-template.md _posts/2026-04-15-your-article-slug.md
```

2. Update the YAML front matter (`title`, `date`, `description`, `categories`, `tags`, `author`, and optional `image`).
3. Write the article body in Markdown using `##` (`<h2>`) and `###` (`<h3>`) headings.
4. Commit and push to `main`:

```bash
git add _posts/2026-04-15-your-article-slug.md
git commit -m "Publish: Your Article Title"
git push origin main
```

Once deployed, the article automatically appears on:
- The homepage (`/`), with the newest post featured at the top
- The chronological Stories archive (`/stories/`)
- The Category archive (`/categories/`)
- The XML sitemap (`/sitemap.xml`)
- The RSS feed (`/feed.xml`)

## 4. SEO Verification Checklist After First Deploy

After your first live deployment, confirm these paths return HTTP 200 under `/garden-stories`:

- `/` (Homepage)
- `/stories/` (Chronological archive)
- `/categories/` (Category archive)
- `/about/` (About page)
- `/sitemap.xml` (XML sitemap)
- `/feed.xml` (RSS feed)
- `/robots.txt` (Crawler directives and sitemap URL)

Submit `/garden-stories/sitemap.xml` in Google Search Console to accelerate indexing.
