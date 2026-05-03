# Deploying to GitHub Pages

This folder is ready to ship as a static site. Follow the steps below from your Mac terminal.

## What's already set up

- `index.html` — landing page with a map link and an indexed list of all 50 companies, grouped by cluster
- `map.html` — the interactive map (links open the company `.html` pages)
- `companies/<slug>.html` — one rendered HTML page per company (works on GitHub Pages)
- `companies/<slug>.md` — the same content as a portable markdown file, for anyone who wants to grep / edit / paste-back
- `companies/_INDEX.md` — markdown index
- `.gitignore`, `.nojekyll` — Pages essentials (the `.nojekyll` tells GitHub to serve files as-is rather than running them through Jekyll, which would otherwise hide files starting with `_`)
- `README.md` — project overview

## Step 1 — Initialize git in the folder

Open Terminal on your Mac and run:

```sh
cd "$HOME/Documents/Claude/Projects/Greater Fort Wayne Top 50"

# Clean up the partial git state from setup, if present:
rm -rf .git

# Fresh init using your local git identity:
git init -b main
git add .
git commit -m "Initial commit: GFW Top 50 visit map and company pages"
```

## Step 2 — Create the GitHub repo

Go to https://github.com/new and:

1. **Repository name:** something like `gfw-top-50` (use `-` not spaces)
2. **Visibility:** Public (you said you wanted public + obscure URL — we won't link it from anywhere indexable)
3. Leave "Add a README" / "Add .gitignore" / "Add license" all **unchecked** — you already have these locally.
4. Click **Create repository**.

GitHub will show you a "...or push an existing repository from the command line" panel. Copy the two commands from that panel, or use these (replace `YOUR-USERNAME` and `YOUR-REPO`):

```sh
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO.git
git branch -M main
git push -u origin main
```

If GitHub prompts for credentials, it'll either pop a browser auth flow (modern git) or ask for a personal access token instead of a password. Walk through whichever your machine uses.

## Step 3 — Enable GitHub Pages

1. Go to your repo's **Settings → Pages** (left sidebar).
2. Under **Source**, select **Deploy from a branch**.
3. **Branch:** `main`, **Folder:** `/ (root)`.
4. Click **Save**.

Within ~30 seconds to a couple minutes, GitHub builds the site and shows the live URL at the top of the Pages settings page. It looks like:

```
https://YOUR-USERNAME.github.io/YOUR-REPO/
```

That's the URL you share with your team. The map is at `<URL>/map.html` and the index is at `<URL>/` (it'll serve `index.html` automatically).

## Step 4 — Updating later

When you make changes locally and want to push them live:

```sh
cd "$HOME/Documents/Claude/Projects/Greater Fort Wayne Top 50"
git add .
git commit -m "Update visit notes for Faztek and Aegis"
git push
```

Pages redeploys automatically within a minute or two of the push.

## Things to keep in mind

- **The site is public.** The URL is obscure (won't show on Google because you're not linking to it from anywhere indexable), but anyone who has the URL can see the prospect data. Don't post it in public Slack channels you wouldn't want a competitor to see.
- **Notes from the map are per-browser.** When teammates view the hosted map, their notes save in their own `localStorage` — you each see only your own notes. That's by design (no backend), but if you want shared visit logs use a Google Sheet or Airtable in parallel.
- **Map tiles need internet.** The hosted map fetches OpenStreetMap tiles and Leaflet from CDNs, so viewers need a normal internet connection. It won't work air-gapped.
- **First load takes a beat.** GitHub Pages deploys can take ~1–2 minutes the first time. If you visit and see a 404 immediately after enabling Pages, wait a minute and refresh.

## Custom domain (optional)

If you want `gfw-map.btprosolutions.com` instead of the `github.io` URL, in Pages settings → **Custom domain** enter your domain and follow the DNS instructions. Free, no extra config.

## Troubleshooting

- **Pages shows a Jekyll error or hides files starting with `_`** — the `.nojekyll` file in the repo root prevents this. Verify it's there: `ls -la .nojekyll`.
- **"Open file" links open the markdown source instead of a rendered page** — make sure you pushed the `.html` files alongside the `.md`. The map links to `companies/<slug>.html`, not `.md`.
- **404 on the map** — your URL needs `/map.html` at the end, or just visit the bare URL to land on `index.html`.
