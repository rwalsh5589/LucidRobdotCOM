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

## Publishing a blog post
Vercel runs `node scripts/generate-posts.js` on every deploy (see `vercel.json`), so `blog/<slug>.html`, `sitemap.xml` and `rss.xml` are rebuilt automatically from `posts.js`. The build fails if a post is missing its page or two posts share a slug.

Every new post needs a unique `slug` and `tags` in `posts.js`. Then:
1. Run `node scripts/generate-posts.js` locally and commit the generated files too (keeps the repo in sync).
2. OG image is optional: if `og/<slug>.png` is missing, pages fall back to `/og-image.png`. To make one, render `og-src/<slug>.svg` to 1200x630 PNG with Playwright if `rsvg-convert` is unavailable.
3. After pushing, verify `https://lucidrob.com/blog/<slug>` returns 200 (not just blog.html).
