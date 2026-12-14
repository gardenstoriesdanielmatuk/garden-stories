---
# ==============================================================================
# GARDEN STORIES - ARTICLE TEMPLATE (DO NOT PUBLISH DIRECTLY FROM _templates/)
# ==============================================================================
# How to publish a new article:
#   1. Copy this file into the `_posts/` directory.
#   2. Rename it using the format: YYYY-MM-DD-your-article-slug.md
#      Example: _posts/2026-04-15-starting-tomatoes-from-seed.md
#   3. Fill in the front matter fields below and remove these comment lines.
#   4. Write your article in Markdown below the closing `---` line.
#   5. Commit and push to `main`. GitHub Pages will publish it automatically
#      to the homepage, Stories archive, Category archive, sitemap, and RSS feed.
# ==============================================================================

layout: post
title: "Your Article Title Here"
date: 2026-01-01 09:00:00 -0500
# Optional: include last_modified_at when you substantially revise an article
# last_modified_at: 2026-01-10 09:00:00 -0500
description: "A clear, natural 1-2 sentence summary (roughly 140-160 characters) used for search engine snippets, Open Graph previews, and article listings."
categories:
  - Vegetables
tags:
  - seeds
  - spring
author: "Daniel Matuk"

# Optional featured image.
# Save images in `assets/images/` and reference them with a leading slash.
# The site automatically applies the GitHub Pages baseurl.
# image:
#   path: /assets/images/your-photo.jpg
#   alt: "Concise, descriptive alt text for accessibility and SEO"
#   caption: "Optional editorial caption displayed beneath the image."
---

Begin your article with an opening paragraph that sets the scene or states the observation clearly. Keep the first paragraph engaging and direct.

## Use H2 Headings for Major Sections

The article title automatically renders as `<h1>`. Use `##` (`<h2>`) for main sections and `###` (`<h3>`) for subsections to maintain a clean, accessible heading hierarchy for both readers and search engines.

### Subsections When Needed

Add supporting details, measurements, dates, or comparisons here.

> Blockquotes work well for brief field notes or notable observations you want to set apart from the main flow of text.

When adding inline images inside an article, use `relative_url` so the path always works with GitHub Project Pages:

```markdown
![Descriptive alt text]({{ '/assets/images/your-photo.jpg' | relative_url }})
```
