# Design System Template

A generic, neutral design-system scaffold built around a **signal-red accent on muted warm-gray + white neutrals**. Intended as a starting point for specialty-healthcare platforms or any product that wants a clinical, evidence-first aesthetic. No brand, no product name, no company-specific copy — drop in your own.

## Contents

| Path | What it is |
|---|---|
| `README.md` | This file — voice, visual foundations, usage notes |
| `SKILL.md` | Agent Skill entrypoint |
| `colors_and_type.css` | Source of truth — CSS variables for color, type, spacing, radii, motion, shadcn aliases |
| `assets/textures/` | Noise + dot-pattern SVG overlays (`texture-noise.svg`, `texture-noise-light.svg`, `texture-ttten.svg`) |
| `preview/` | Token preview cards (type, colors, spacing, components) |
| `ui_kits/website/` | Generic marketing-site patterns (hero, stats, features, testimonials, CTA) |
| `ui_kits/dashboard/` | Generic SaaS admin (sidebar, stat cards, chart, inbox list) |
| `ui_kits/widget/` | Generic embeddable chat widget (bubble, agent/user messages, CSAT) |

---

## CONTENT FUNDAMENTALS

### Voice
**Direct, confident, evidence-first.** Claims are supported by numbers. Placeholder copy in the kits uses generic verticals (patients, visits, appointments) — swap in your own domain.

### Person
**Second person ("you") when addressing the customer.** First-person plural ("we") sparingly.

### Tone
- Direct and specific — imperatives preferred.
- Sentence case for headlines and button labels.
- Em dashes (—) for rhetorical pause.

### Emoji
**Not used.** Use lucide icons throughout.

---

## VISUAL FOUNDATIONS

### Color mood
**Signal red against muted warm neutrals.** Two worlds in alternation:
- **Dark sections** on `#1A1A18` (near black) with a radial red cone from the top.
- **Light sections** on `#F7F7F5` (off-white), `#FFFFFF` (cards), or `#F5F0E8` (optional warm) with subtle noise grain.

Red `#CC0000` is the only accent; `#990000` handles pressed/hover. Optional warm sand (`#F5F0E8` / `#E8E0D4`) provides a quieter backdrop when warmth is needed. No blue, no purple, no gradients beyond red → deep-red on highlights.

### Typography
- **Plus Jakarta Sans** for headlines, body, buttons (400/500/600/700/800). Tight tracking (-0.02em) on display sizes.
- **Lora** (serif) sparingly, for editorial / testimonial moments.
- **Geist Mono** for tokens, IDs, and code.

### Spacing & rhythm
- Section vertical padding: `py-16` → `py-32` (64–128px).
- Container: `max-w-7xl mx-auto px-4 sm:px-6 lg:px-8`.
- Feature rows 50/50, flipping every odd index.

### Backgrounds
- Two-tone alternation between off-white and white.
- Radial red cones on dark sections.
- SVG noise textures applied via `::after` at 5–8% opacity, `mix-blend-mode: overlay` (dark) or `multiply` (light).

### Animation
- Apple-motion easing — `cubic-bezier(0.25, 0.46, 0.45, 0.94)`.
- 150ms micro / 200ms hover / 600ms scroll reveal.
- Respect `prefers-reduced-motion`.

### Borders & radii
- Default 1px `#EDEDEA` (light-gray) on light surfaces; `rgba(255,255,255,0.08)` on dark.
- `--radius-md: 8px` default; cards 12px; pills full.

### Shadow system
- **Scene surface:** `0 2px 12px rgba(26,26,24,.05), 0 0 0 1px #EDEDEA`.
- **Elevated:** `0 6px 24px rgba(26,26,24,.08)`.
- **Floating card:** `0 4px 24px rgba(26,26,24,.12)` + `backdrop-filter: blur(8px)`.

---

## ICONOGRAPHY

Use **[lucide](https://lucide.dev)** end to end. `<script src="https://unpkg.com/lucide@latest"></script>`, then `lucide.createIcons()`.

- Style: 1.5px stroke, rounded, outlined. 24px nominal.
- Inline 16px; card icons 24px; feature tiles 48px inside tinted chips.
- Color inherits (`currentColor`); red-primary in tinted chips, cool-gray inline.

No emoji. No hand-drawn SVGs.

---

## CAVEATS

- No logos, client names, or brand imagery are bundled — this is a neutral template.
- Copy inside the UI kits uses generic, domain-agnostic placeholders (e.g. "Active users", "Resolved"). Replace with your product language.
- Fonts are Google Fonts CDN imports; swap to self-hosted if needed.
