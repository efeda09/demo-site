# Updating this site

This site is built with [Hugo](https://gohugo.io) and deploys automatically to GitHub Pages
whenever you edit files on GitHub — no local setup required. Edit any file in the browser
(click the pencil icon on GitHub), commit the change, and the site rebuilds in about a minute.
Check the **Actions** tab on the repo to watch the build.

## Common edits

**Change your bio, tagline, or interests**
Edit `content/_index.md`.

**Add or update a paper**
Edit `data/papers.yaml`. For the job market paper, edit the `job_market_paper` block. For
everything else, add an entry under `working_papers` or `published_papers`.

**Add a teaching entry**
Edit `data/teaching.yaml` and add a new `- course: / role: / institution: / term:` block.

**Add an award, talk, blog post, or news item**
Edit the matching file in `data/`: `awards.yaml`, `talks.yaml`, `writing.yaml`, `news.yaml`.

**Change your photo**
Upload a new image to `static/images/`, then update `photo` in `hugo.toml` to point to it
(path is relative, no leading slash — e.g. `images/new-photo.jpg`).

**Update your CV**
Upload a new PDF to `static/files/`, then update `cv` in `hugo.toml` to match the filename.

**Add social links**
Edit the `[params.social]` section in `hugo.toml` — fill in `github`, `scholar`, or `linkedin`
with full URLs. Empty fields are automatically hidden on the site.

## Turning the footer credit or directory listing on/off

In `hugo.toml`, under `[params.mysite]`:
- `credit = true/false` — the small "Created using GaryKing.org/mysite" footer line.
- `discovery = true/false` — an invisible marker in the page source that lets GaryKing.org/mysite
  find and list your site. Visitors never see it.

## Previewing before it goes live

Every change goes live automatically once merged to `main`. If you want to preview a change
first, make it in a separate branch and open a pull request — GitHub Pages will still only
publish from `main`.
