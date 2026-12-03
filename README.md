# Security Notes Site

A chill Jekyll site for GitHub Pages: journey log, writeups, and a blog. Kept separate from my private Obsidian vault.

## Deploy (no local setup needed)

1. Create a GitHub repo named `YOUR-USERNAME.github.io` (public).
2. Upload everything in this folder to the repo root. Rename `_gitignore` to `.gitignore`.
3. Edit `_config.yml`: set `url`, `author`, `github`, etc.
4. Repo **Settings > Pages > Build and deployment**: Source = *Deploy from a branch*, Branch = `main`, folder `/ (root)`.
5. Wait a minute or two, then visit `https://YOUR-USERNAME.github.io`.

Using a different repo name instead? Set `baseurl: "/repo-name"` in `_config.yml`.

## Adding content

- **Post:** `_posts/YYYY-MM-DD-title.md` with front matter (`title`, `date`, `tags`).
- **Writeup:** `_writeups/anything.md` with front matter (`title`, `date`, `platform`, `difficulty`, `tags`).
- **Journey:** edit `journey.md` and change each `<li>` class to `done` / `doing`.
- **Colors:** tweak the variables at the top of `assets/css/style.css`.

## Preview locally (optional)

```bash
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000.

## Keeping it separate from Obsidian

Treat the vault as private drafts and this repo as the published copy. When a note is worth sharing, copy it over by hand and clean it up. Don't point the repo at your vault folder or sync them, so private notes can't leak.

## Publishing rules for myself

- Retired / practice content only. No live HTB or active CTF solutions.
- Never commit real credentials, tokens, VPN configs, or client/employer data.
- Redact IPs, hostnames, and usernames from anything that isn't a lab target.
- Don't post vulnerabilities in real systems you don't own or have permission to test.
