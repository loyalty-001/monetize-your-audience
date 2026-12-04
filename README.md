# Monetize — The creator classroom

A free creator learning hub with eight lessons and sixteen independently hosted YouTube videos.

## Features

- Responsive course library with topic filters and search
- Click-to-load privacy-enhanced YouTube player, two videos per lesson
- Browser-local lesson progress, notes, and a 30-day checklist
- Platform playbooks and six accessible reading dialogs
- Affiliate scenario calculator with visible, editable assumptions
- Keyboard navigation and reduced-motion support

## Hosting

Live site: https://monetize-your-audience.pages.dev

This repository is connected to the existing Cloudflare Pages project. Push changes to `main` to deploy automatically. Preview branch deployments are disabled.

Single-file static site. No build command or package installation required. Cloudflare output directory and root directory are `/`.

Progress is stored only in the current browser using localStorage. No backend or account is required. External fonts and video thumbnails require internet access. Embedded videos belong to their respective creators and may change availability.
