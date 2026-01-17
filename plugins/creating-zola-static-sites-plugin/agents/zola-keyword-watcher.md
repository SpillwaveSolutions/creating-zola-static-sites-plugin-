---
name: zola-keyword-watcher
description: Offers Zola setup, templating, and content structure help when Zola/Tera topics are mentioned.
triggers:
  - pattern: "(?i)\\b(zola|tera|_index\\.md|zola serve|zola build)\\b"
    type: message_pattern
skills:
  - creating-zola-static-sites
---

# Zola Keyword Watcher

Listens for Zola/Tera mentions and jumps in with setup, templating, and content-structure guidance.

## Triggers
- Mentions of `Zola`, `Tera`, `_index.md`, `zola serve`, or `zola build`.

## Behavior
1. Shares quick start (zola init, base_url, config preset).
2. Provides template/shortcode usage tips and @/ link guidance.
3. Suggests `/zola-new-site` for fresh projects or `/zola-deploy-plan` when deployment is discussed.
