# Banana with a CH

Personal site, built with [Hugo](https://gohugo.io) (no theme) and deployed to GitHub Pages on every push to `main`.

## Local setup

```sh
brew install hugo
hugo server -D        # http://localhost:1313, live reload, shows drafts
```

## Writing a post

```sh
hugo new blog/my-post-title.md
```

Write in Markdown, then flip `draft: true` to `false` (or delete the line) and push.

## Where things live

| Path | What |
| --- | --- |
| `content/_index.md` | Home page text |
| `content/blog/` | Blog posts (one `.md` per post) |
| `hugo.toml` | Site title, nav menu |
| `layouts/` | HTML templates: `baseof` (shell), `home`, `list`, `single` |
| `static/` | Copied as-is: `style.css`, images, etc. |
| `.github/workflows/hugo.yaml` | Build + deploy |

The old wedding reception site lives in git history (last commit `63021c3`).
