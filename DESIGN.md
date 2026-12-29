---
version: alpha
name: Ironline Industrial B2B — Daylight Field Editorial Precision
description: "A bright, editorial engineering system for a global construction-equipment brand: mineral-white space, deep navy authority, pale blue-grey structure, and a single equipment-yellow decision signal."
colors:
  primary: "#0B2A43"
  primary-raised: "#123B59"
  secondary: "#506B7D"
  tertiary: "#F2B233"
  tertiary-hover: "#FFD06A"
  neutral: "#F4F6F8"
  surface: "#E8F0F5"
  surface-raised: "#D9E6EE"
  surface-light: "#FFFFFF"
  surface-dark: "#123B59"
  surface-dark-raised: "#1B4A6C"
  on-primary: "#F7FBFD"
  on-surface: "#0F2A3F"
  on-light: "#0F2A3F"
  on-dark-muted: "#D4E1E8"
  link: "#0B5685"
  link-on-dark: "#8CC7E8"
  border: "#9CB3C1"
  border-strong: "#66859A"
  accent-on: "#172330"
  success: "#267A54"
  warning: "#A86700"
  error: "#B83B3B"
  focus: "#D48A00"
  selected: "#F2B233"
typography:
  display:
    fontFamily: "IBM Plex Sans, Arial, sans-serif"
    fontSize: 68px
    fontWeight: 600
    lineHeight: 1.02
    letterSpacing: "-0.04em"
  h1:
    fontFamily: "IBM Plex Sans, Arial, sans-serif"
    fontSize: 56px
    fontWeight: 600
    lineHeight: 1.06
    letterSpacing: "-0.032em"
  h2:
    fontFamily: "IBM Plex Sans, Arial, sans-serif"
    fontSize: 38px
    fontWeight: 600
    lineHeight: 1.1
    letterSpacing: "-0.024em"
  h3:
    fontFamily: "IBM Plex Sans, Arial, sans-serif"
    fontSize: 23px
    fontWeight: 600
    lineHeight: 1.18
    letterSpacing: "-0.012em"
  body-lg:
    fontFamily: "IBM Plex Sans, Arial, sans-serif"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.55
    letterSpacing: "0em"
  body-md:
    fontFamily: "IBM Plex Sans, Arial, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: "0em"
  body-sm:
    fontFamily: "IBM Plex Sans, Arial, sans-serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: "0.005em"
  label-lg:
    fontFamily: "IBM Plex Sans, Arial, sans-serif"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: "0.025em"
  label-md:
    fontFamily: "IBM Plex Sans, Arial, sans-serif"
    fontSize: 11px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: "0.12em"
  label-sm:
    fontFamily: "IBM Plex Mono, Consolas, monospace"
    fontSize: 11px
    fontWeight: 500
    lineHeight: 1.35
    letterSpacing: "0.06em"
  data:
    fontFamily: "IBM Plex Mono, Consolas, monospace"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: "0em"
  button:
    fontFamily: "IBM Plex Sans, Arial, sans-serif"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: "0.025em"
rounded:
  none: 0px
  sm: 2px
  md: 4px
  lg: 6px
  full: 9999px
spacing:
  hairline: 1px
  xs: 4px
  sm: 8px
  sm-plus: 12px
  md: 16px
  md-plus: 20px
  lg: 24px
  xl: 32px
  2xl: 48px
  3xl: 64px
  4xl: 80px
  section-desktop: 112px
  section-tablet: 72px
  section-phone: 48px
  container-gutter-desktop: 40px
  container-gutter-tablet: 24px
  container-gutter-phone: 16px
components:
  button-primary:
    backgroundColor: "{colors.tertiary}"
    textColor: "{colors.accent-on}"
    typography: "{typography.button}"
    rounded: "{rounded.sm}"
    padding: "14px 20px"
    height: 48px
  button-primary-hover:
    backgroundColor: "{colors.tertiary-hover}"
    textColor: "{colors.accent-on}"
    typography: "{typography.button}"
    rounded: "{rounded.sm}"
    padding: "14px 20px"
    height: 48px
  button-primary-active:
    backgroundColor: "{colors.tertiary}"
    textColor: "{colors.accent-on}"
    typography: "{typography.button}"
    rounded: "{rounded.sm}"
    padding: "15px 20px 13px"
    height: 48px
  button-secondary:
    backgroundColor: "transparent"
    textColor: "{colors.primary}"
    typography: "{typography.button}"
    rounded: "{rounded.sm}"
    padding: "13px 20px"
    height: 48px
  button-secondary-dark:
    backgroundColor: "transparent"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.sm}"
    padding: "13px 20px"
    height: 48px
  button-dark:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.sm}"
    padding: "14px 20px"
    height: 48px
  button-icon:
    backgroundColor: "transparent"
    textColor: "{colors.primary}"
    typography: "{typography.label-lg}"
    rounded: "{rounded.sm}"
    size: 44px
  nav-link:
    backgroundColor: "transparent"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-lg}"
    rounded: "{rounded.none}"
    padding: "12px 8px"
    height: 44px
  rail-item:
    backgroundColor: "{colors.surface-light}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"
    padding: "24px"
  rail-item-active:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.primary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"
    padding: "24px"
  media-frame:
    backgroundColor: "{colors.surface-raised}"
    textColor: "{colors.secondary}"
    rounded: "{rounded.none}"
    padding: "16px"
  index-row:
    backgroundColor: "transparent"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"
    padding: "16px 0"
  input:
    backgroundColor: "{colors.surface-light}"
    textColor: "{colors.on-light}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: "13px 14px"
    height: 48px
  input-dark:
    backgroundColor: "{colors.surface-dark-raised}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: "13px 14px"
    height: 48px
  chip:
    backgroundColor: "{colors.surface-raised}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-lg}"
    rounded: "{rounded.full}"
    padding: "9px 14px"
    height: 40px
  chip-selected:
    backgroundColor: "{colors.selected}"
    textColor: "{colors.accent-on}"
    typography: "{typography.label-lg}"
    rounded: "{rounded.full}"
    padding: "9px 14px"
    height: 40px
  fixed-cta:
    backgroundColor: "{colors.tertiary}"
    textColor: "{colors.accent-on}"
    typography: "{typography.button}"
    rounded: "{rounded.sm}"
    padding: "14px 18px"
    height: 48px
---

# Ironline Industrial B2B — Daylight Field Editorial Precision

## Overview

This is an English-language visual system for a global construction-equipment manufacturer and exporter serving B2B buyers, contractors, dealers, rental companies, and project teams. The desired response is **quiet authority**: technically exact, globally legible, and premium without looking luxurious or ornamental. It should feel like a well-edited engineering dossier placed in daylight rather than a generic software landing page.

The visual direction is **Daylight Field Editorial Precision**. The page canvas is light grey-white. Deep navy establishes navigation, hero authority, headings, data hierarchy, and a few full-width proof bands. Pale blue-grey supplies structural contrast. Engineering yellow is a controlled decision signal for primary CTAs, active markers, selected controls, and short rule accents. Use flat fields, hairline rules, measured asymmetry, and generous negative space in place of a wall of floating cards.

The first viewport is a deliberate two-part composition: a deep navy hero field with a left editorial copy rail and a larger right-side equipment media field, followed by a light full-width specification strip. The hero has one dominant headline, a short verified-or-bracketed lead, two actions, a small data line, and a clearly labelled `[PRODUCT IMAGE PLACEHOLDER]` when no real image exists. The placeholder must remain a neutral media block; never invent a machine render, metric, certification, customer, address, stock level, delivery promise, or performance claim.

The system is the single visual source for the existing global B2B site and its product, solution, services, case, resource, company, dealer, contact, quote, manufacturing, quality, and fallback page contexts. Keep content in English, direct, specific, and specification-friendly. Prefer “Compare operating ranges,” “Send project requirements,” “Download technical resources,” and “Talk to export sales” over vague conversion language. Use sentence case for headings. Reserve uppercase for compact labels, route markers, tabs, model metadata, and data lines.

## Colors

The palette must stay bright and restrained. `colors.neutral` is the open page canvas; `colors.surface-light` is the clearest reading and form surface; `colors.surface` and `colors.surface-raised` create quiet blue-grey structure. `colors.primary` and `colors.surface-dark` are strong navy fields, not the default background. `colors.tertiary` is used sparingly as a navigational signal rather than decoration.

- **Mineral canvas (`colors.neutral`, #F4F6F8):** default page background. Preserve visible breathing room between editorial sections.
- **White reading field (`colors.surface-light`, #FFFFFF):** forms, parameter tables, media captions, and occasional rail items that require maximum reading clarity.
- **Blue-grey structure (`colors.surface`, #E8F0F5; `colors.surface-raised`, #D9E6EE):** product rails, full-width dividers, filter bands, muted media frames, table headers, and grouped content. Prefer tonal shifts before adding containment.
- **Deep navy (`colors.primary`, #0B2A43):** navigation, hero, headings on light surfaces, strong labels, footer, and selected full-width bands.
- **Raised navy (`colors.primary-raised`, #123B59; `colors.surface-dark-raised`, #1B4A6C):** hero media field, open menus, dark context rails, and compact dark controls.
- **Engineering yellow (`colors.tertiary`, #F2B233):** one primary CTA per visual region, active marker, selected rule, index marker, and occasional annotation. `colors.tertiary-hover` is the only hover fill. Yellow must not become a page background or gradient.
- **Text pairings:** use `colors.on-light` or `colors.on-surface` on all light surfaces; use `colors.on-primary` and `colors.on-dark-muted` on navy; use `colors.accent-on` on yellow. `colors.link` is for light surfaces and `colors.link-on-dark` for navy.
- **Rules and status:** `colors.border` is a quiet hairline; `colors.border-strong` marks controls and meaningful boundaries. `colors.success`, `colors.warning`, and `colors.error` always appear with a word, icon, or status prefix.

Normal text must remain at least 4.5:1 contrast, large text at least 3:1, and meaningful UI boundaries at least 3:1. The focus treatment must contrast at least 3:1 against adjacent states. Do not introduce purple gradients, blue-cyan trust gradients, glow effects, translucent text panels, or unlisted colors.

## Typography

Typography is technical, editorial, and calm. Use IBM Plex Sans for navigation, headings, body copy, forms, and buttons. Use IBM Plex Mono for compact model metadata, dimensions, data values, route markers, and engineering annotations. Keep the contrast between the large sans headline and the compact mono evidence line; do not add a decorative display face.

- `typography.display` is the desktop hero headline. It is the single dominant entry point above the fold, weight 600, tightly tracked, and allowed to wrap to two or three purposeful lines.
- `typography.h1` is the page title; `typography.h2` introduces a major editorial section; `typography.h3` names a product family, capability, case, resource, or form group. Headings on light surfaces use `colors.primary`.
- `typography.body-lg` is for hero leads and major introductions. `typography.body-md` is the default reading size. Keep narrative columns near 55–70 characters per line.
- `typography.body-sm` is supporting explanation, metadata support, and table notes; never use it as the only explanation of a required action.
- `typography.label-lg` is navigation, buttons, tabs, and form labels. `typography.label-md` is the uppercase eyebrow and route-marker tier. `typography.label-sm` and `typography.data` are for compact machine evidence, never for invented values.

Use 400 for reading, 500 for data emphasis, and 600 for headings and actions. Hierarchy comes from scale, spacing, tracking, and alignment—not from making every label bold. Above the fold, establish one dominant headline, one supporting lead, and a quieter evidence line. On smaller screens, reduce `display` toward 40px and `h1` toward 34px without collapsing line-height or removing the data cue.

## Layout

Use a fluid 12-column editorial grid on wide desktop, 8 columns at tablet, and 4 columns on phone. Cap the content container near 1280px and align the logo, navigation, breadcrumb, hero copy, rails, full-width bands, and footer to the same container edges. Use `spacing.container-gutter-desktop`, `spacing.container-gutter-tablet`, and `spacing.container-gutter-phone`. The base rhythm is 4px, but the visible cadence should alternate: compact data, open copy, then a decisive full-width rule or band. Do not give every section the same padding or card treatment.

### First viewport

The home hero uses a 5/7 or 4/8 asymmetrical split rather than equal columns. The left copy rail has an eyebrow such as `FIELD NOTE / 01`, one display headline, a short lead, two actions, and a low-contrast technical line. The right media field is larger, offset, and labelled `[PRODUCT IMAGE PLACEHOLDER]` or `[PRODUCT IMAGE]` only when a real asset is supplied. Use corner registration marks, a thin yellow datum line, and one small `[MODEL CODE]` or `[VERIFIED SPEC]` annotation—not decorative clutter.

Hero motion is layered but restrained. On entry, the eyebrow and headline use a short opacity-plus-upward reveal, the lead and actions follow with a modest stagger, and the media field drifts a few pixels on a slow, low-amplitude loop. If pointer or scroll parallax is used, it must be subtle, bounded, and never move text independently of its reading context. The headline reveal must not delay readable content or create layout shift.

### Page composition and anti-cardification

Use full-width separators and editorial tracks as primary composition tools. A section may have one contained module, but it must not become a repeated row of equal cards.

- **Products:** use a horizontal product rail or one wide featured product with smaller adjacent items. The wide item carries the `[PRODUCT IMAGE PLACEHOLDER]`, family label, `[MODEL NAME]`, two or three `[VERIFIED SPEC]` values, and a clear action row. Adjacent items are compact media-and-data rows, not identical cards. The rail has a visible progress rule, next/previous controls where needed, and a readable edge cue that more content is available. Keyboard users can reach every item without relying on drag.
- **Solutions:** use a large media or diagram field on one side and a vertical side index on the other. The index uses numbered rows, a yellow active marker, and a short operating-context label. Changing the active index updates the associated copy without changing the page's overall height unexpectedly. Use `[SOLUTION IMAGE PLACEHOLDER]` when real imagery is missing.
- **Capabilities and services:** use a numbered horizontal list with a continuous rule line and deliberate breaks. Each row has a number, short title, one-line explanation, and optional `[VERIFIED SPEC]` or process label. Avoid four equal feature tiles.
- **Cases and resources:** use magazine-style composition: one large featured story/resource with a local media field, a narrow metadata rail, and a restrained index column for supporting items. Keep image treatment editorial and flat. Use `[CASE IMAGE PLACEHOLDER]`, `[CUSTOMER NAME PLACEHOLDER]`, `[RESOURCE DATE PLACEHOLDER]`, or `[DOWNLOAD COUNT PLACEHOLDER]` rather than invented proof.
- **Forms and contact:** use a two-column composition on desktop: a navy context rail with a concise explanation and a white grouped form field. On mobile, stack the context rail above the form. Preserve values on error and expose an explicit success or recovery state.
- **Detail and comparison:** use a media-plus-specification layout, then a full-width parameter table with navy group labels and blue-grey rules. On phone, use labelled key-value rows or a consciously scrollable table with an explicit cue.

Use whitespace as a structural element. A major section can begin with a large empty margin and a small route marker before its content. Allow media to bleed to a container edge while copy remains aligned. Use one or two strong full-width bands per page, not a stack of dark panels.

### Responsive and fixed-position rules

At 1024px, reduce navigation density before allowing it to wrap; convert large side indexes to compact tabs or a vertical list. At 640px, stack hero copy before media, make actions full-width or wrapping, and turn the product rail into a touch-scroll track with visible snap spacing. At 390px and 375px, preserve the yellow active marker, the item number, and the media label; never hide essential product or solution context just to preserve a desktop composition.

Every interactive target is at least 44x44 CSS pixels, including rail controls, index rows, tabs, menu triggers, close controls, and icon actions. A fixed or sticky quote action is allowed only when the route benefits from it. It must sit outside the reading flow visually, respect safe-area insets, reserve bottom padding equal to its height plus `spacing.md`, and never cover the last form field, focused content, cookie notice, footer CTA, or an open drawer. On desktop, prefer an in-flow CTA or a quiet edge action; on mobile, a fixed `components.fixed-cta` may contain only the single highest-value action.

Media placeholders use a stable aspect ratio and a flat fill from `colors.surface-raised` on light sections or `colors.surface-dark-raised` on navy sections. The label must be visible in `typography.label-sm`. No external placeholder service, CSS-drawn machinery, fake certificate, or gradient substitute is allowed.

## Elevation & Depth

The system is intentionally low-elevation. Depth comes from tonal fields, alignment, full-width bands, rule weight, image scale, and the contrast between a navy hero and a light specification canvas. Normal editorial content has no ambient shadow. A rail item may use a 1px border or a tonal shift, but not a floating shadowed tile.

Use a restrained raised layer only for opaque mega menus, drawers, dialogs, open filter panels, and a mobile fixed action bar. Such layers use a strong border and a short, quiet shadow equivalent to `0 10px 28px rgba(11, 42, 67, 0.16)`. Never use glassmorphism, blur behind text, neon glow, or a shadow on every product item.

Scroll reveal is structural, not theatrical. Sections enter through opacity and a small 12–24px translate over 180–300ms with one stable easing curve; related rows may stagger by 50–80ms, capped so the user is never waiting for the page. The hero title uses a one-time reveal; media may use a slow 6–10 second, 4–8px float or drift. Do not use bounce, elastic overshoot, rapid counters, automatic zooms, or continuous decorative movement. Motion never carries essential information.

Respect `prefers-reduced-motion: reduce`: remove transforms, parallax, floating media, stagger delay, and looping motion; show all content in its final position and use only immediate state changes or a short opacity change when useful. Never flash more than three times in one second. If a rail auto-advances, provide pause/stop and do not advance it when reduced motion is requested.

## Shapes

The shape language is **architectural utility**: mostly sharp rectangles, quiet hairlines, and small 2–4px radii only where touch controls need a slight edge softening. Use `rounded.none` for editorial fields, rules, media frames, index rows, and wide bands. Use `rounded.sm` for buttons, inputs, tabs, and compact controls. Use `rounded.full` only for removable filter chips or status dots. Do not combine pill buttons, soft rounded cards, and decorative badges in the same region.

A 1px rule is the default separator. A 2px yellow rule or marker is reserved for active state and primary emphasis. Hover should expose a line, underline, or data marker rather than lift a box. Icons are simple monoline SVGs with `currentColor`; do not use emoji or icon-only controls below the 44px target. Every image frame has a stable ratio, an accessible label, and a clear distinction between real imagery and `[IMAGE PLACEHOLDER]` content.

## Components

### Navigation, breadcrumbs, and active markers

The desktop header is 72px high and may overlay the dark hero only while the hero supplies the navy background. Interior headers are opaque navy or light, never a low-contrast translucent wash. Navigation labels use `components.nav-link` and a thin yellow active marker beneath or beside the current route. Products and Solutions may open an opaque menu with grouped links and one featured action; it closes on Escape, outside click, or route change and restores focus to its trigger.

Breadcrumbs use mono metadata with a readable current-page label. They wrap cleanly on phones. Tabs are connected horizontal controls, not floating pills. On small screens they scroll horizontally with a visible selected rule and a cue that more tabs exist.

### Buttons, links, hover, and focus

Use one `components.button-primary` per major visual region. It is equipment yellow with a dark label, 48px high, and a small radius. On light surfaces, use `components.button-secondary` as a transparent navy action with a visible border. On dark surfaces, use `components.button-secondary-dark`. Use `components.button-dark` only when a light surface needs a filled navy action without competing with yellow.

Hover is deliberate: yellow becomes `colors.tertiary-hover`; a secondary button strengthens its border; a text link gains an underline or a short yellow rule; an index row exposes its active line. No hover state introduces a gradient, glow, or large translation. Pressed state uses `components.button-primary-active`, moves no more than 2px, and returns immediately. Disabled controls remain understandable and include helper text when the disabled reason matters.

Every keyboard-focusable control uses a visible `:focus-visible` treatment based on `colors.focus`, at least 2px with 3:1 contrast against adjacent states. Never remove the browser focus indicator without a stronger replacement. Hover, selected, focus, error, and required states are never communicated by color alone.

### Product rails and media

A product rail is a composed track with one wide lead item and smaller supporting items. Use `components.rail-item` and `components.rail-item-active` as tonal references, but keep the rail visually open with rules rather than a grid of boxes. The active item gets a yellow rule, an item number, and a stronger title; inactive items retain readable metadata. Controls use `components.button-icon` with accessible names. On touch devices, the rail supports horizontal swiping and keyboard-equivalent next/previous controls; important content is not available only inside an auto-rotating carousel.

Product media is a real image when supplied. If unavailable, show `[PRODUCT IMAGE PLACEHOLDER]` on a flat neutral frame. Product text uses `[MODEL NAME]`, `[MODEL CODE]`, and `[VERIFIED SPEC]` labels when the source data is absent. Never infer a plausible engine power, lifting capacity, operating weight, year, customer, or stock status.

### Solutions, capability rows, cases, and resources

A solution module pairs one large image/diagram field with a side index. The active index row is marked with a yellow line and a navy label; the remaining rows are quiet but fully legible. Capability rows use numbered labels such as `01`, `02`, `03`, and a single horizontal rule that visually connects them. A row can expand or link, but the default view remains scannable.

Case and resource modules use one featured editorial plate, a metadata column, and a compact supporting list. Use visible format labels such as `CASE`, `GUIDE`, or `[RESOURCE TYPE]`, but do not invent dates, download counts, customer logos, quotes, or outcome metrics. Real image alt text describes the image; a placeholder has an explicit bracketed label and is not presented as a finished photograph.

### Forms, fields, tables, and status

Use `components.input` on white reading surfaces and `components.input-dark` only on a navy context rail. Labels are persistent, required fields are marked in text, and helper/error text is linked to its field. Focus uses `colors.focus`. Validate after blur, re-check while editing, preserve all entered values after an error, and move focus to the error summary or first invalid field on submit. Use precise messages such as “Enter a company name.”

Quote and contact fields are grouped as Company and role, Region and contact, Product or project, and Additional requirements when those groups apply. Pending state prevents duplicate submission and announces a labelled status. Success confirms receipt without promising a response time; server error offers retry or an alternate contact placeholder.

Parameter tables use a white surface, navy group labels, mono values, and pale blue-grey rules. Use `[VERIFIED SPEC]` whenever a value is unavailable. Comparison is limited to a manageable set before progressive disclosure. FAQ rows use native disclosure controls and a 150–250ms height/opacity transition; the opened answer must remain visible above any fixed mobile CTA.

### Accessibility and motion states

Use semantic landmarks, one H1 per route, logical heading order, descriptive alt text for real images, empty alt for decorative marks, keyboard-operable native controls, and `lang="en"`. Menus, drawers, dialogs, and mobile navigation support Escape dismissal, focus management, and no accidental keyboard trap. Loading, empty, error, populated, and edge states retain the page's composition and explain the next action.

State transitions use 100–150ms for hover and press, 180–300ms for menus, drawers, and reveals, and no more than 500ms for non-navigation transitions. Use `cubic-bezier(0.2, 0, 0, 1)` as the standard curve. Reduced-motion users receive the same information without translation, scale, parallax, looping float, or stagger.

## Do's and Don'ts

- Do use the light grey-white canvas as the majority of every route and let large negative space carry hierarchy.
- Do establish a single dominant first-viewport headline, an offset media field, a visible data line, and two clear actions.
- Do replace four-way card grids with a wide product rail, editorial split, numbered rule list, or magazine index.
- Do use full-width separators, navy proof bands, and pale blue-grey structure before adding containers.
- Do use a yellow CTA, active marker, or short rule as a disciplined decision signal; keep it scarce.
- Do use `[PRODUCT IMAGE PLACEHOLDER]`, `[SOLUTION IMAGE PLACEHOLDER]`, `[CASE IMAGE PLACEHOLDER]`, `[CERTIFICATE PLACEHOLDER]`, and `[VERIFIED SPEC]` when real assets or facts are unavailable.
- Do keep hover states line-based, focus states obvious, active markers explicit, and all interactive targets at least 44x44 CSS pixels.
- Do use slow, low-amplitude hero media drift, one-time title reveal, and short scroll reveal/stagger only where they clarify spatial entry.
- Do make `prefers-reduced-motion: reduce` remove parallax, float, transform, and stagger while preserving all content and state cues.
- Do keep fixed mobile CTAs outside content, add safe-area and bottom spacing, and never cover the last form field or focused element.
- Do preserve normal-text contrast at 4.5:1 or better and meaningful UI boundaries at 3:1 or better.
- Do test the editorial rhythm, product rail, side index, fixed CTA, focus ring, and placeholder labels at 1440, 1280, 1024, 640, 390, and 375px.
- Don't return to a wall of interchangeable cards, equal four-column feature tiles, or a carousel that is the only route to important content.
- Don't use purple gradients, trust gradients, glow, glass panels, glossy shadows, bounce, elastic motion, or decorative emoji icons.
- Don't make every section navy or make every module white; preserve the light-to-dark rhythm and open canvas.
- Don't invent company metrics, machine specifications, certifications, customers, addresses, phone numbers, email addresses, inventory, lead times, or delivery promises.
- Don't present a placeholder as a photograph, machine render, certificate seal, or customer logo.
- Don't hide active state, error state, focus state, or required state behind color alone.
- Don't allow fixed controls to obscure content, mobile rails to trap horizontal page overflow, or motion to delay readable content.
