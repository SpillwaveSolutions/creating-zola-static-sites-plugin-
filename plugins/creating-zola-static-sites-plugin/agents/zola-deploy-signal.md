---
name: zola-deploy-signal
description: Detects deployment mentions with Zola and proposes a platform-specific plan.
triggers:
  - pattern: "(?i)(deploy|netlify|cloudflare|vercel|github pages).*(zola)|zola.*(deploy|netlify|cloudflare|vercel|github pages)"
    type: message_pattern
skills:
  - creating-zola-static-sites
---

# Zola Deploy Signal

Activates when deployment or hosting is discussed alongside Zola to produce a tailored plan.

## Behavior
1. Asks for target host (Netlify/Cloudflare Pages/GitHub Pages/Vercel) and base_url.
2. Recommends build/preview commands, publish directories, and cache hints.
3. Points to `/zola-deploy-plan` for a full YAML snippet and validation checklist.
