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

Single-file static site. No build command or package installation required.

Existing Cloudflare Pages site: https://monetize-your-audience.pages.dev

Upload `index.html` to that Pages project to deploy this version. Publishing code to this GitHub repository alone does not update a direct-upload Cloudflare Pages project. If using a new Git-connected Pages project, select `main`, leave the build command blank, and use the repository root (`/`) as the output directory.

Progress is stored only in the current browser using localStorage. No backend or account is required. External fonts and video thumbnails require internet access. Embedded videos belong to their respective creators and may change availability.
