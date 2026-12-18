# Project: LucidRob.com

## Available CLI Tools
Always use these CLIs to complete tasks. Never ask the user to do something manually that can be done through a CLI tool.

- **GitHub CLI** (`/opt/homebrew/bin/gh`) — repo management, PRs, issues, auth
- **Vercel CLI** (`/opt/homebrew/bin/vercel`) — deployments, env vars, project config
- **Supabase CLI** (`/opt/homebrew/bin/supabase`) — database, migrations, local dev, auth

## Deployment
- GitHub repo: https://github.com/rwalsh5589/LucidRobdotCOM
- Production URL: https://lucidrobdotcom.vercel.app
- Every push to `main` auto-deploys via Vercel GitHub integration

## Rules
- Always prefer CLI tools over asking the user to use a web UI
- Never commit `.env` files — secrets go in `.env` and Vercel environment variables
- Production branch: `main`

## Publishing a blog post (REQUIRED steps)
Individual post pages (`/blog/<slug>`) are static files generated from `posts.js`. Editing `posts.js` alone leaves the post URL as a 404. Every new post MUST include a unique `slug` and `tags` field, and after editing `posts.js` you must run:

1. `node scripts/generate-posts.js` ... creates `blog/<slug>.html`, updates `sitemap.xml` and `rss.xml`.
2. Generate the OG image `og/<slug>.png` (1200x630). `scripts/generate-og-images.js` needs `rsvg-convert`; if it is missing, run only the SVG step and render `og-src/<slug>.svg` with Playwright: `chromium.launch()`, viewport 1200x630, `page.goto('file://.../og-src/<slug>.svg')`, `page.screenshot({path:'og/<slug>.png'})`. Optionally add a `THEMES` entry for the slug in `scripts/generate-og-images.js`.
3. `git add posts.js blog/<slug>.html og/<slug>.png og-src/<slug>.svg sitemap.xml rss.xml` and push.
4. Verify `https://lucidrob.com/blog/<slug>` returns 200, not just blog.html.
