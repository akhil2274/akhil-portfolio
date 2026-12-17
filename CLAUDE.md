# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A personal portfolio site for a DevOps engineer, served at https://akhilpro.website. The whole site is one self-contained file, `index.html`, with an inline `<style>` and an inline `<script>`. There is no build step, package manager, framework, linter, or test suite.

To preview, open `index.html` in a browser or serve the folder (e.g. `python -m http.server`).

## Structure of `index.html`

- **Head:** SEO and Open Graph meta tags, an inline SVG data-URI favicon, and Google Fonts (Inter for body, Fraunces for display headings, JetBrains Mono for code-style text).
- **CSS:** Design tokens are CSS custom properties on `:root`. The theme is light, white and blue: a navy scale (`--navy-950` … `--navy-600`), `--blue`, `--ice`, paper/ink tokens (`--paper*`, `--ink*`, `--muted`, `--line`), plus shadow, radius, font, `--maxw` and `--ease` tokens. Use these tokens, not hard-coded colors. Responsive `@media` rules sit next to the components they affect, not in one block. Animations are turned off under `prefers-reduced-motion`, both in CSS and through the `reduceMotion` flag in the script.
- **Markup:** `<main>` holds sections with anchor ids (`#skills`, `#experience`, `#assistant`, `#certifications`, `#contact`) that the nav links to. Experience projects use an accessible ARIA tab pattern (`role="tab"` / `role="tabpanel"`, `aria-selected`, `hidden`, roving `tabindex`, arrow-key navigation). To add a project, you need a new tab button and a matching panel.
- **Script:** One vanilla-JS IIFE in ES5 style (`var`/`function`). It handles the scroll progress bar and nav state, the mobile menu, the project tabs, `.reveal` scroll animations and nav scroll-spy (both through IntersectionObserver), count-up stats, mouse-move tilt and spotlight effects, the animated CI/CD "pipeline" stages in the hero (`#stages`, `#pipeStatus`, `#pipeBar`), and the chat widget. Keep new code in the same style.

## Chat widget

The AI assistant is a separate app hosted at `https://chat.akhilpro.website` (`CHAT_URL` in the script). It is not part of this repo. The portfolio embeds it as an iframe inside `#chatPanel`, and creates that iframe only on the first open so the page loads fast. Any element with the `data-open-chat` attribute opens the panel. Escape and a click on the backdrop close it. The panel can be expanded on desktop and is full-screen on mobile.

## Content source

`new_resume.pdf` is the source resume. It is gitignored, so it may exist locally without being committed. When you update site content (experience, skills, certifications, metrics), keep `index.html` consistent with it, including the meta description and OG tags.
