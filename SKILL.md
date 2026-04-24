---
name: design-system-template
description: A neutral design-system template with a red + muted warm-neutral palette. Use as a starting point for specialty-healthcare or other clinical / evidence-first products. Contains tokens, fonts, textures, and three generic React UI kits (marketing site, admin dashboard, chat widget).
user-invocable: true
---

Read `README.md` first for voice, visual foundations, and iconography. Then explore:

- `colors_and_type.css` — single source of truth for tokens. Import first in any artifact.
- `assets/textures/texture-noise*.svg` — apply at low opacity with `mix-blend-mode: overlay` (dark) or `multiply` (light).
- `ui_kits/website/` — generic marketing-site patterns (hero, stats, features, testimonials, CTA).
- `ui_kits/dashboard/` — generic SaaS admin (sidebar, stat cards, chart, inbox).
- `ui_kits/widget/` — generic embeddable chat widget.
- `preview/` — token preview cards, also reusable as copy-paste patterns.

**When creating visual artifacts:** copy needed assets out of `assets/`, import `colors_and_type.css`, reference UI kits as pattern libraries. Never hand-roll SVG for icons — link lucide via `<script src="https://unpkg.com/lucide@latest"></script>`.

**Hard rules:**
- No emoji.
- Red `#CC0000` is the only accent. No blue, no purple.
- Plus Jakarta Sans for headlines / body / buttons. Lora serif for editorial only. Geist Mono for tokens.
- Sentence case for headlines and buttons. Imperatives preferred. Em dashes for rhetorical pause.
- No product-specific names or brands — this template is domain-agnostic.

If invoked without guidance, ask what surface (landing page / dashboard screen / widget / slide deck), confirm fidelity vs. exploratory, and produce an HTML artifact from the nearest UI kit.
