---
name: zola-deploy-plan
description: Generate a Zola deployment plan for Netlify, Cloudflare Pages, GitHub Pages, or Vercel with caching and link-check guidance.
parameters:
  - name: target
    description: Deployment target (netlify|cloudflare|github|vercel; default netlify).
    required: false
    default: netlify
  - name: base_url
    description: Site base_url to bake into config/deploy snippet (e.g., https://example.com).
    required: false
  - name: skip_external
    description: Include --skip-external-links in the validation steps (true/false; default true).
    required: false
    default: true
skills:
  - creating-zola-static-sites
---

# Zola Deploy Plan

Produces a ready-to-apply deployment recipe per platform, including config tweaks, cache hints, and validation commands.

## Usage

```
/zola-deploy-plan
/zola-deploy-plan --target cloudflare --base_url https://docs.example.com
/zola-deploy-plan --target github --skip_external false
```

## What It Does
1. Sets `base_url` and output dir guidance for the chosen host (Netlify/Cloudflare Pages/GitHub Pages/Vercel).
2. Recommends build commands (`zola build`, `zola check --skip-external-links` toggle) and artifact paths.
3. Provides platform-specific YAML snippets (Netlify `netlify.toml`, GitHub Actions, Cloudflare Pages, Vercel `vercel.json`) with caching.
4. Calls out common sharp edges (quoted dates, missing @/ links, `public/` publish dir).
5. Adds post-deploy checks: feed presence, 404 handling, and CDN asset verification.
