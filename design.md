# Portfolio Design Document

The full design doc lives in this repo. This file is a placeholder for the
design notes, color tokens, type scale, and component decisions behind
the jj-dev.net portfolio site.

## At a glance

- **Aesthetic:** Apple-style — generous whitespace, frosted glass nav, restrained color, SF system font stack.
- **Theming:** dark by default, light mode toggle persisted in `localStorage`. All colors driven by CSS variables on `:root` / `[data-theme="light"]`.
- **Layout:** single page, three sections (hero / about / projects), 1080px max content width.
- **Projects:** responsive auto-fill grid of 9 cards, IntersectionObserver fade-in.
- **Motion:** subtle — `fadeInUp` on hero, staggered card reveal, `translateY(-4px)` hover lift.

Full design doc to be expanded here.
