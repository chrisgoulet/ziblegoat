# Agent rules

These rules apply to every AI tool that edits this repo (ChatGPT, Claude, Cursor, Grok Bot, Codex, and others).

- GitHub `main` is the single source of truth. This repo does not reveal a deploy host or project. If it deploys anywhere later (Vercel, etc.), merging to `main` is the only path to production.
- Always pull the latest `main` first, work on a branch, and open a pull request. Never push straight to `main`, and never deploy directly (no `vercel --prod`, no dashboard uploads, no manual file uploads to a host).
- Layout: the repo root currently has only `README.md` and a file named `testing`. There is no app source, package manifest, scripts, or deploy config. How to run, build, and test is unclear from the repo; do not guess.
- Never commit secrets, API keys, passwords, door codes, or personal/guest data. Use the host's environment variables.
- Do not invent facts, prices, stats, testimonials, or links in public-facing content.
- If this project later adds security headers, SEO metadata, sitemap/robots, or similar files, keep them in sync when adding pages.
