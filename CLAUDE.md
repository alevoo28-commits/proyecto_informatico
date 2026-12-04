# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Single-page marketing site for **NexoMatrix**, a Chilean B2B IT consultancy (student project vinculado a DUOC UC). Static HTML/CSS/JS — no build tool, no package manager, no framework, no dependencies. Open `index.html` directly in a browser or serve the folder with any static file server to preview.

There is no lint/test/build command — the whole "toolchain" is a text editor and a browser.

## Files

- `index.html` — the entire site, one page, anchor-linked sections (`#inicio`, `#soluciones`, `#casos`, `#respaldo`, `#contacto`). Section order in the DOM **is** the nav order and the page's narrative order — reordering a section means reordering both the `<section>` block and the corresponding `<li>` in `.site-nav ul` (and usually the footer "Enlaces" list too).
- `styles.css` — one stylesheet, no preprocessor, organized top-to-bottom as: design tokens (`:root`) → reset/base → utilities → one block per page section, in the same order the sections appear in `index.html`. Responsive rules live in a single media-query block near the end of the file (breakpoints at 1100px, 900px, 700px, 480px), not inline next to each component.
- `script.js` — one IIFE, no modules/bundler. Handles: dynamic footer year, mobile nav toggle, contact form (client-side validation + `mailto:` submission, no backend), header scroll state, and scroll-reveal via `IntersectionObserver`.

## Design system (`styles.css` tokens)

Color scheme is **solid navy + amber accent — deliberately no gradients** on brand elements (logo, buttons). This was a deliberate choice away from an earlier blue→purple/cyan gradient palette that read as generic AI-generated design; don't reintroduce gradients on `.btn`, `.brand-mark`, or `.brand-text`.

- `--c-primary` (`#0b1d3a`, navy) / `--c-primary-h` (`#14295c`, hover) — brand/CTA color, always flat.
- `--c-accent` (`#d98e2e`, amber) / `--c-accent-soft` (`#b9741f`) — used sparingly for highlights: eyebrow markers, underlines, hover states, stat/metric numbers. Not a background fill for large areas.
- `--grad-primary` and `--grad-accent` are aliased directly to the solid `--c-primary`/`--c-accent` (not real gradients) so existing `background: var(--grad-*)` rules across the file stay flat automatically — keep it that way rather than re-introducing multi-stop gradients there.
- `--grad-hero` is a real (navy-only) gradient used for dark section backgrounds (`hero`, `#tecnologias`, `final-cta-layout`) — this one is fine to keep as a gradient since it's a single-hue depth effect, not a brand-color gradient.
- `--c-navy` / `--c-navy-mid` / `--c-indigo` are darker supporting blues for dark-section backgrounds and secondary text tints.
- Card/section pattern: most content cards (`.service-card`, `.trust-card`, `.learning-card`, `.cert-card`, `.ia-case-card`, `.knowledge-item`, `.steps-list li`) share the same shape — light surface, soft border, `--shadow-xs`→`--shadow-md` on hover, a thin accent bar (`::before`/`::after`) that animates in on hover, and entrance animation via the `.is-visible` class toggled by the `IntersectionObserver` in `script.js`. When adding a new card-style component, add its selector to *both* the CSS entrance-animation rule (`opacity:0` / `.is-visible` block near the end of `styles.css`) and the `querySelectorAll(...)` list in `script.js`'s `initScrollReveal`, or it won't fade in.
- `.section` / `.section-alt` alternate plain and tinted (`--grad-surface`) backgrounds down the page for visual rhythm — keep that alternation when inserting/reordering sections.

## Content notes

- The page is deliberately short: the owner asked for only the text needed to win clients. Keep each card to one or two sentences and resist adding sections back (the earlier version had ten).
- `#soluciones` holds exactly three offers, each with a named audience (`.service-for`): legacy-system modernization (agroindustry), managed IT for small offices (with the Ley 21.719 data-protection hook), and an internal AI assistant. `#casos` describes real systems in use, anonymized by client type; don't name clients or add metrics unless the user provides them.
- Primary CTA is WhatsApp (`.btn-accent`, amber, used on both WhatsApp buttons). The contact form still has no backend: `initContactForm` in `script.js` builds a `mailto:` link; that's the function to change if a real endpoint is added.
- Logo image files in the project root (ChatGPT, Gemini, etc.) and `Logo_DuocUC.svg` are no longer referenced by the page.
