# My playground repo
# Newsgab Trending URLs WordPress Plugin

This plugin collects trending AI, robotics, and emerging technology links from the past 12 hours, filters them with the OpenAI API (default `gpt-4o-mini`), and stores unique URLs for 72 hours. A shortcode-driven page renders the links as clickable URLs, while a WordPress admin dashboard shows run status, token usage, and manual run controls.

## Features
- Fetch candidates from NewsAPI (optional) and public Reddit feeds.
- Filter and deduplicate URLs via OpenAI to keep only the most relevant items within the last 12 hours.
- Avoid repeats seen in the last 72 hours and log basic metadata (topic, source, published time).
- Automatically provision a public page at `/newsgab-trending-urls/` using the `[newsgab_trending_urls]` shortcode.
- Admin dashboard with settings for API keys, topics, per-topic limits, manual run button, and OpenAI usage stats.
- WP-Cron task scheduled hourly by default; can also be triggered from Plesk cron hitting `wp-cron.php` or the admin run link.

## Setup
1. Copy the plugin folder into `wp-content/plugins/`.
2. Activate **Newsgab Trending URLs** from the WordPress admin.
3. Open **Newsgab → Newsgab Dashboard** to add your OpenAI API key (required for filtering) and optional NewsAPI key.
4. Adjust topics (one per line) and per-topic limits as needed.
5. Visit `/newsgab-trending-urls/` to see the clickable list of URLs logged in the last 72 hours.

## Notes
- If no OpenAI key is provided, the plugin still lists deduplicated URLs from NewsAPI/Reddit using simple keyword heuristics.
- The OpenAI request is capped at 3000 `max_tokens` per call, and the plugin keeps a running total of token usage.
- The manual run link on the dashboard executes immediately and records results under the current admin account.

## Downloadable ZIP
- Click the button below to download the packaged plugin ZIP directly from this repository.

<p align="left">
  <a href="dist/newsgab-trending.zip" download style="padding: 10px 16px; background-color: #2d7ff9; color: #fff; border-radius: 6px; text-decoration: none; font-weight: 600;">
    ⬇️ Download newsgab-trending.zip
  </a>
</p>

- You can also find the file at `dist/newsgab-trending.zip`. Upload it via **Plugins → Add New → Upload Plugin** or unzip it into `wp-content/plugins/`.

## Publishing this repo to GitHub
1. Create an empty repository on GitHub (do not add a README/license from their UI).
2. In your local checkout, set the GitHub repo as the origin: `git remote add origin https://github.com/<username>/<repo>.git`.
3. Push the existing history to GitHub: `git push -u origin work` (replace `work` with your current branch name if different).
4. Future updates can be pushed with `git push` after committing changes locally.

Alternatively, you can use the helper script:
- `scripts/publish_to_github.sh https://github.com/<username>/<repo>.git [branch]`
- The script adds/updates `origin`, verifies you have a clean working tree, and pushes the current branch by default.

### Using `scripts/publish_to_github.sh`
Run the helper from the repository root whenever you want to publish to GitHub without typing the individual `git` commands.

1. Make sure it’s executable (done once): `chmod +x scripts/publish_to_github.sh`
2. Execute it with your repo URL and optional branch (defaults to the current branch):
   ```bash
   bash scripts/publish_to_github.sh https://github.com/<username>/<repo>.git [branch]
   ```
   Example for your repo: `bash scripts/publish_to_github.sh https://github.com/Buttsie/Search-API.git work`

What it does automatically:
- Checks that your working tree is clean (no uncommitted changes).
- Adds or updates the `origin` remote to the URL you pass in.
- Pushes the specified branch (or your current branch) with `git push -u origin <branch>`.

### Quick publish to `https://github.com/Buttsie/Search-API.git` from this workspace
If you want to push from here (without a local checkout), run the following in this repository:

```bash
# 1) Configure the origin to your empty GitHub repo
git remote add origin https://github.com/Buttsie/Search-API.git

# 2) Push the current branch (default branch name here is "work")
git push -u origin work
```

If you prefer the helper script, the equivalent one-liner is:

```bash
bash scripts/publish_to_github.sh https://github.com/Buttsie/Search-API.git work
```

Notes:
- You need network access and a Git credential helper or PAT available in this environment when prompted by `git push`.
- If you have already added another remote named `origin`, run `git remote remove origin` first or re-run the helper script which resets `origin`.