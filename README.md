# Yifan Liu — Personal Website

Source of <https://Yifan-Liu2006.github.io>, built with [Jekyll](https://jekyllrb.com) on the
[AcademicPages](https://github.com/academicpages/academicpages.github.io) theme.

## Structure

| Path | Purpose |
| --- | --- |
| `_config.yml` | Site identity, author sidebar, social links |
| `_data/navigation.yml` | Top navigation |
| `_pages/about.md` | Home page (`/`) |
| `_pages/cv.md` | Markdown CV (`/cv/`) |
| `_data/cv.json` + `_pages/cv-json.md` | JSON-driven CV (`/cv-json/`) |
| `_data/authors.yml` | Author metadata used by `author_profile` pages |
| `images/` | Avatar, favicons, web manifest |
| `files/` | Static downloads (`files/cv.pdf`) |
| `scripts/` | `cv_markdown_to_json.py` — regenerate `_data/cv.json` from `cv.md` |

## Local preview

Ruby 3.x and Bundler are required:

```bash
bundle install
bundle exec jekyll serve
# http://127.0.0.1:4000
```

Alternatively, with Docker:

```bash
docker compose up
```

## Publishing

Push to `master`. GitHub Pages builds the site automatically; no GitHub Actions workflow is used.

## Adding publications or teaching later

1. Create `_publications/` or `_teaching/` and add entries with the relevant `collection:` front matter.
2. Re-add the collection definition in `_config.yml` (`collections:` and the matching `defaults:` block).
3. Re-create the archive page and add its link to `_data/navigation.yml`.

The empty Publications and Teaching pages were removed because there is no content yet.
