# Personal Academic Homepage Maintenance Guide

This project is a Jekyll-based academic homepage. The main content is controlled by YAML data files and Markdown files, so most updates do not require editing HTML.

## Local preview

Run the site from the project root:

```bash
bundle install
bundle exec jekyll serve
```

Then open the local URL printed by Jekyll, usually:

```text
http://127.0.0.1:4000/academic-homepage/
```

If you change `_config.yml`, stop and restart `bundle exec jekyll serve`.

## Main profile

Edit `_data/profile.yml`.

Important fields:

- `primary_name`: your displayed name.
- `navbar_name`: the name shown in the top navigation bar.
- `positions`: affiliation lines shown under your name.
- `email`: contact email. It is currently blank because no public email was provided; the homepage hides the email row until you fill it.
- `gscholar`: Google Scholar ID. Current value is `a4H_EhIAAAAJ`.
- `github`: GitHub username. Current value is `MJianM`.
- `short_bio`: the biography shown on the homepage.
- `portrait_url`: profile photo. It currently uses your public GitHub avatar URL. To use a local photo, put the image in `assets/images/photos/`, then set `portrait_url` to something like `/assets/images/photos/portrait.jpg`.

If you want to show education, experience, or awards, uncomment and fill the relevant sections in `_data/profile.yml`, then set `show_experience: true` in `_data/display.yml`.

## Publications

Each publication is one Markdown file under `_publications/<year>/`.

Example:

```yaml
---
title: "Paper Title"
date: 2026-06-11 00:01:00 +0800
selected: true
pub: "Conference or Journal Name"
pub_date: "2026"
pub_last: ' <span class="badge badge-pill badge-publication badge-success">Accepted</span>'
abstract: >-
  One or two sentence summary for the homepage and publications page.
authors:
  - Jianming Ma
  - Collaborator Name
links:
  Paper: https://example.com/paper
  Code: https://github.com/MJianM/example
---
```

Notes:

- `selected: true` shows the paper on the homepage.
- `selected: false` keeps it only on the Publications page.
- `date` controls sorting. Use the publication date when available.
- `pub_last` is optional and can show badges such as Accepted, Spotlight, Oral, or Best Paper.
- If the author name appears in `_data/authors.yml`, custom display settings such as bold text or links are applied.

To add a new paper, create a new file such as `_publications/2026/2026-new-paper.md` and follow the same front matter format.

## Authors

Edit `_data/authors.yml`.

The current file makes `Jianming Ma` bold in all publication author lists. You can add collaborator links like this:

```yaml
"Collaborator Name":
  url: https://scholar.google.com/scholar?q=Collaborator+Name
```

## Navigation

Edit `_data/navigation.yml`.

The current navigation only shows:

- Home
- Publications

The template still contains Blog and Showcase pages, but they are hidden from the navbar. Add them back only if you want to maintain those sections.

## Homepage sections

Edit `_data/display.yml`.

Current settings:

- `show_experience: false`
- `show_news: false`
- `show_selected_publications: true`

Set `show_news: true` only after replacing the example files in `_news/` with real news.

## Deployment with GitHub Pages

For a project page repository named `academic-homepage`, keep this in `_config.yml`:

```yaml
baseurl: "/academic-homepage"
```

For a user homepage repository named `MJianM.github.io`, change it to:

```yaml
baseurl: ""
```

Then push the repository to GitHub and enable GitHub Pages in repository settings.

Recommended Pages settings:

- Source: Deploy from a branch
- Branch: `main`
- Folder: `/ (root)`

After GitHub Pages finishes building, visit the Pages URL shown in the repository settings.

## Common changes

Change the homepage bio:

1. Open `_data/profile.yml`.
2. Edit the HTML inside `short_bio`.
3. Preview with `bundle exec jekyll serve`.

Add a paper:

1. Create `_publications/<year>/<year>-paper-slug.md`.
2. Fill title, date, venue, authors, abstract, and links.
3. Add missing collaborators to `_data/authors.yml` if you want links.

Replace the avatar:

1. Put your photo in `assets/images/photos/`.
2. Set `portrait_url: /assets/images/photos/your-photo.jpg`.
3. Update `portrait_caption`.

Show news:

1. Replace all example files in `_news/` with real updates.
2. Set `show_news: true` in `_data/display.yml`.

## Current data sources used

- Google Scholar profile: https://scholar.google.com/citations?user=a4H_EhIAAAAJ&hl=en
- GitHub profile: https://github.com/MJianM
- PolyFlow code: https://github.com/MJianM/PolyFlow
