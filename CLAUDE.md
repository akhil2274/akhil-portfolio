# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A personal portfolio site for a DevOps engineer, served at https://akhil.website. The entire site is one self-contained file, `index.html`, with inline `<style>` and an inline `<script>`. There is no build step, package manager, framework, linter, or test suite.

To preview, open `index.html` directly in a browser or serve the folder (e.g. `python -m http.server`).

## Structure of `index.html`

- **Head:** SEO/Open Graph meta tags, an inline SVG data-URI favicon, and Google Fonts (Inter, Space Grotesk, JetBrains Mono).
- **CSS:** Design tokens are CSS custom properties on `:root` (dark theme: `--bg`, `--surface`, `--accent: #00ff88`, etc.). Use these tokens rather than hard-coded colors. Responsive breakpoints are scattered `@media` rules next to the components they affect (around 420/600/800/860/900px). Animations are disabled under `prefers-reduced-motion`.
- **Markup:** `<main>` holds sections with anchor ids (`#skills`, `#experience`, `#assistant`, `#certifications`, `#contact`) linked from the nav. Experience projects use an accessible ARIA tab pattern (`role="tab"` / `role="tabpanel"`, with `aria-selected`, `hidden`, and arrow-key navigation).
- **Script:** A single vanilla-JS IIFE (ES5 style, `var`/`function`) handles the mobile menu, project tabs, `.reveal` scroll animations via IntersectionObserver, the animated CI/CD "pipeline" stages in the hero, and the chat widget.

## Chat widget

The AI assistant is a separate app hosted at `https://chat.akhil.website` (`CHAT_URL` in the script). It is not part of this repo. The portfolio embeds it as an iframe inside `#chatPanel`. The iframe is created lazily on first open, so page load stays fast. Any element with the `data-open-chat` attribute opens the panel. Escape and a click on the backdrop close it. The panel can be expanded on desktop and is full-screen on mobile.

## Content source

`new_resume.md` is the source resume. It is gitignored, so it may exist locally without being committed. When updating site content (experience, skills, certifications, metrics), keep `index.html` consistent with it, including the meta description and OG tags.
