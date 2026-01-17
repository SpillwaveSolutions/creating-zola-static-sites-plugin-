---
name: zola-new-site
description: Initialize a Zola site with config/template presets (blog/docs) and a ready-to-run serve/build checklist.
parameters:
  - name: preset
    description: Config/template preset to apply (blog|docs; defaults to blog).
    required: false
    default: blog
  - name: theme
    description: Theme name or git URL if you want to use an existing theme instead of the bundled templates.
    required: false
  - name: check
    description: Include zola check/build steps in the recipe (true/false; default true).
    required: false
    default: true
skills:
  - creating-zola-static-sites
---

# Zola New Site

Bootstrap a Zola project with sensible config, templates, and verification steps so you can start writing content immediately.

## Usage

```
/zola-new-site
/zola-new-site --preset docs
/zola-new-site --preset blog --theme https://github.com/getzola/after-dark
```

## What It Does
1. Suggests `zola init <site>` and copies the preset config (`blog.toml` or `docs.toml`) from the skill assets.
2. If no theme is provided, copies the bundled templates/shortcodes (base, section, page, 404, figure, youtube) into `templates/`.
3. Lays out starter content structure with `_index.md` sections vs. page files.
4. Adds taxonomy hints (tags/categories) and RSS/Atom feed options from the config templates.
5. If `--check` is true, provides the serve/build/check commands to validate the site locally.
