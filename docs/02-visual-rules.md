# 02 — Visual rules

## Typography

- **Two typefaces, maximum.** A sans that does everything (headlines, body, buttons, labels) and, optionally, a serif or display face as an editorial accent.
- **One sentence, one typeface.** Never write a headline half in the sans and half in the serif ("Sites that convert. *Processes that run themselves.*" in two faces). The accent face is for whole standalone lines: a quote, a big step number, a closing line.
- **No single-word emphasis.** Don't accent one word or phrase of a headline with another color, italic, bold or a gradient: it's the commonest tell of a generated page. The whole headline carries the message; hierarchy comes from size, weight and placement.
- **No monospace** unless the brand includes one. "Tech" doesn't need mono to look technical.
- **No all-caps eyebrows by default.** Don't put a tracked-out uppercase label above every heading. Add a label only when it carries real information (a step in a sequence, a category the visitor filters by), in sentence case, same sans, muted color.
- Don't add a font, even for a single effect (ASCII art, a counter), without asking.
- Headlines wrap in 1–2 lines on desktop. If a headline breaks into 3 narrow lines, widen its container.
- Subtitles: `font-weight: 400`, around 75–80% foreground opacity. Bold subtitles compete with the headline.

## Color

- **One primary** for CTAs, links, active states and key lines.
- **Supporting tones** of the primary (a deeper and a mid version) can be mixed in freely.
- **One accent** (usually warm against a cool primary). Use it as *one* focal point per section: a check icon, the lead node in a diagram, the top layer of a stack, a hover state. Never fill a headline or the primary CTA with it.
- **Contrast:** body text and secondary text pass WCAG AA (4.5:1). Accent-colored text is the usual failure; darken it or make it large text.
- **Black is black.** When a surface is meant to be black, use true black (`#000`) or a deliberate brand dark chosen for the brief. A tinted near-black (`#0B0B0B`, `#111`, `#0C0F12`) standing in for black is a template default. Never saturated navy.
- **Neutral background** is barely tinted off-white, not pure gray. Cards are white on it.
- **Hairlines** for borders: foreground at ~9% opacity.
- **On-color text:** when a panel is filled with a dark or brand color, set every text color inside it explicitly (title white, labels `white/50`, body `white/70–85`). Global heading colors will otherwise override inherited color.

## Theme

- Lock one theme for the whole site. Light usually fits small-business buyers better; dark can feel cold or "for developers".
- Keep the other theme's tokens defined but unused, so switching later is one class.

## Radius

- **Radius follows hierarchy.** Define a small scale (for example 4 / 8 / 16px) and assign it by role: controls and badges, cards, large panels. One radius on everything regardless of hierarchy reads as the SaaS template kit.
- Keep it consistent within a role: every card of one kind uses the same radius.
- Zero radius or fully round are valid choices when the brief calls for them; decide, don't default.
- Sweep the codebase for stray radius utilities when you change the scale.

## Shadow and material

- **Shadow means elevation.** Use a shadow only on things that float above the page: menus, popovers, a floating nav, a hero card over an image. Elements that sit in the flow use a hairline border or a surface tint instead. The same soft grey shadow (`rgba(0,0,0,.1)`) under every card is a template default.
- **Don't chop everything into identical rounded cards.** Use a list, a table, a diagram or a split layout when the content fits them better.
- Glass effects (blurred translucent backgrounds) go on floating elements only, like a pill nav.

## Backgrounds

- Plain by default. No dot grids, hairline grids, or noise unless the brand calls for it.
- If you use a gradient hero, keep the area behind the copy lightest (maximum contrast) and let the color deepen away from it. A very light grain overlay (SVG `feTurbulence`, opacity ~0.06, `mix-blend-mode: overlay`) is fine.
- When text has to sit on top of a busy graphic, fade the whole graphic (e.g. opacity 0.3) before trying to cut holes in it. Don't swap the graphic.

## Graphics

- Prefer one signature graphic (a diagram of how the service works) reused across the site, in compact and full variants, over many unrelated illustrations.
- Diagrams over card grids when explaining a system.
- Give graphics room. Don't shrink a graphic to make space for chrome.
- Line charts: smooth curves through the data points (Catmull-Rom converted to cubic Bézier).
- No CSS border triangles for tails or arrows. Use an SVG path or remove it.
- Brand logos come from an icon set (e.g. simple-icons); check that an icon exists before importing it.

## Template defaults to avoid

Adapted from Anthropic's [`frontend-design` skill](https://github.com/anthropics/skills/tree/main/skills/frontend-design). AI-generated design right now clusters around a few looks. They're defaults, not choices, and they appear whatever the subject. Where the brief leaves an axis free, don't spend it on one of these:

1. A warm cream background (near `#F4F1EA`) with a high-contrast serif display and a terracotta or warm-clay accent (near `#D97757`).
2. A near-black background with a single bright acid-green or vermilion accent.
3. A broadsheet layout with hairline rules, zero radius and dense newspaper-like columns.
4. The SaaS-card kit: content chopped into identical rounded cards, one radius on everything regardless of hierarchy, the same soft grey shadow under each, gradient washes as decoration.
5. Template chrome: a tracked-out ALL-CAPS eyebrow above every heading; meta strings joined with middle dots (`A · B · C`); labels built as `WORD — fragment`; a tinted near-black standing in for black; a monospace face for small data labels; a `→` appended to link and button text.

If the brief asks for one of these looks, follow the brief: its words always win.

