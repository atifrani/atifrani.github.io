---
name: Axel Tifrani, portfolio
description: Un parcours Data, IA et Cloud lu comme un plan de métro.
colors:
  paper: "#ffffff"
  paper-2: "#f3f3f1"
  ink: "#1d1d1b"
  ink-2: "#4a4a46"
  rule: "#d9d9d4"
  plaque: "#13234b"
  plaque-text: "#ffffff"
  plaque-text-muted: "#c9d2ea"
  line-data: "#ffcd00"
  line-cloud: "#003ca6"
  line-ia: "#00814f"
  line-teach: "#8d5ba6"
  action: "#d7141a"
  action-dark: "#a50f14"
typography:
  display:
    fontFamily: "Atkinson Hyperlegible Next, Segoe UI, sans-serif"
    fontSize: "clamp(2.4rem, 5vw, 3.6rem)"
    fontWeight: 800
    lineHeight: 1.15
    letterSpacing: "-0.025em"
  headline:
    fontFamily: "Atkinson Hyperlegible Next, Segoe UI, sans-serif"
    fontSize: "clamp(1.5rem, 3vw, 2.1rem)"
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: "-0.01em"
  title:
    fontFamily: "Atkinson Hyperlegible Next, Segoe UI, sans-serif"
    fontSize: "1.35rem"
    fontWeight: 700
    lineHeight: 1.15
  body:
    fontFamily: "Atkinson Hyperlegible Next, Segoe UI, sans-serif"
    fontSize: "1.0625rem"
    fontWeight: 400
    lineHeight: 1.6
  label:
    fontFamily: "Atkinson Hyperlegible Next, Segoe UI, sans-serif"
    fontSize: "0.8rem"
    fontWeight: 700
    lineHeight: 1
rounded:
  focus: "4px"
  track: "5px"
  plaque: "10px"
  panel: "12px"
  plaque-lg: "16px"
  pill: "999px"
spacing:
  xs: "6px"
  sm: "10px"
  md: "16px"
  gutter: "24px"
  lg: "40px"
  section-mobile: "64px"
  section: "88px"
components:
  button-terminus:
    backgroundColor: "{colors.action}"
    textColor: "{colors.paper}"
    typography: "{typography.title}"
    rounded: "{rounded.pill}"
    padding: "14px 22px 14px 16px"
  button-terminus-hover:
    backgroundColor: "{colors.action-dark}"
  plaque-title:
    backgroundColor: "{colors.plaque}"
    textColor: "{colors.plaque-text}"
    typography: "{typography.headline}"
    rounded: "{rounded.plaque}"
    padding: "10px 22px 12px"
  line-chip:
    backgroundColor: "{colors.paper-2}"
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    rounded: "{rounded.pill}"
    padding: "5px 10px 5px 6px"
  tool-tag:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.pill}"
    padding: "5px 14px"
---

# Design System: Axel Tifrani, portfolio

## Overview

**Creative North Star: "Le Plan de métro"**

The page is transit signage. A career is a network: four saturated lines (Data, Cloud, IA, Enseignement) run through real, dated stations and meet at the Logbrain interchange. Everything borrows from the way a metro system explains itself to a hurried traveller: white signage ground, near-black ink, one hyperlegible grotesque, thick round-capped strokes, white stations ringed in ink, and section names on navy enamel plaques. The reader should be able to find their way without reading prose.

Density is calm and wayfinding-led: generous section padding, one idea per section, lists laid out like departure boards. Colour is coded, never decorative. Each line colour means a domain wherever it appears, and red means only one thing: the terminus, where you book a call.

**Key Characteristics:**
- White signage ground with near-black ink; colour arrives only as line codes.
- One typeface, Atkinson Hyperlegible Next, from 400 to 800.
- Navy enamel plaques for section titles and the hero panel.
- Thick rounded tracks (10–11px) with white stations ringed in ink.
- Red reserved for the terminus action.
- Departure-board lists with ruled rows and tabular numerals.

## Colors

A neutral signage system carrying four coded line colours and one reserved action red.

### Primary
- **Plaque Navy** (plaque): enamel station-plaque ground for every section title, the hero panel and the closing terminus band. It is the page's structural voice, not an accent.

### Secondary
- **Terminus Red** (action): the appointment button, the end station of the method route, the Terminus roundel and the dot inside the button's station glyph. Darkens to **Deep Terminus** (action-dark) on hover.

### Tertiary
- **Ligne Data Yellow** (line-data): the Data line on the map, its chips and expertise bars; also the text-selection highlight.
- **Ligne Cloud Blue** (line-cloud): the Cloud line; doubles as the focus ring and inline text-link colour.
- **Ligne IA Green** (line-ia): the IA line.
- **Ligne Enseignement Violet** (line-teach): the teaching line.

### Neutral
- **Signage White** (paper): page ground, station fills, chart panel.
- **Platform Grey** (paper-2): alternating section bands, chip ground, row hover.
- **Signage Ink** (ink): text, station rings, the drawn route bars, departure-board top rules.
- **Secondary Ink** (ink-2): supporting copy, dates, meta, nav links.
- **Rule Grey** (rule): hairline row dividers, header border, tag outlines.
- **Plaque White** (plaque-text) and **Plaque Mist** (plaque-text-muted): primary and secondary text on navy.

### Named Rules
**The Terminus Rule.** Red marks the destination and nothing else: the booking action and the end of a route. It never decorates, never signals error, never colours a heading that is not an arrival.

**The Line Code Rule.** A line colour always means its domain. Data is yellow everywhere, Cloud blue everywhere; a colour is never borrowed for emphasis. New content picks the line it belongs to.

## Typography

**Display Font:** Atkinson Hyperlegible Next (with Segoe UI, sans-serif), self-hosted, variable 200–800
**Body Font:** the same family

**Character:** A single signage grotesque, built for legibility first. Hierarchy comes from weight and size, never from a second family.

### Hierarchy
- **Display** (800, clamp 2.4–3.6rem, 1.15, -0.025em): the name in the hero plaque. The closing question uses a near sibling (700, clamp 2–3.2rem, -0.02em).
- **Headline** (700, clamp 1.5–2.1rem, -0.01em): section titles, always set on a plaque.
- **Title** (700, 1.2–1.5rem, 1.15): station names in the route and timeline, expertise names, board-row titles; also the terminus button at 1.1rem.
- **Body** (400, 1.0625rem, 1.6): running copy, held to 34–70ch measures.
- **Label** (700, 0.8rem, line-height 1): line chips. Meta and dates sit at 0.9rem in Secondary Ink.

### Named Rules
**The One Sign Face Rule.** One family across the whole page, including the SVG map labels. Weight carries hierarchy.

**The Timetable Rule.** Years, dates, counts and durations use tabular numerals.

## Layout

A centred 1200px column with 24px gutters. Sections pad 88px top and bottom (64px under 680px) and alternate Signage White and Platform Grey bands; the contact section closes on a full-bleed navy band (96px). Section heads sit 40px above content with a 70ch measure.

The hero is a 5:7 grid: navy plaque on the left, the network map on the right, 40px gap. At 960px it stacks to one column and the header nav hides, leaving brand and the terminus button. Under 680px the map keeps a 620px minimum width and scrolls horizontally inside the gutter, with a swipe hint below.

Route-shaped content is laid out on a track: the method is three stations plus a terminus on a horizontal bar (vertical under 680px), the career is a vertical line with stations at 64px indent. Lists of articles, repos and activity are departure boards: 2px ink top rule, hairline rows, a 9.5rem meta column, title column, and an arrow column.

Breakpoints: 960px (stack hero, hide nav, single-column expertise) and 680px (tighter sections, scrollable map, vertical route, two-column board rows).

## Elevation & Depth

Flat. Depth is printed, not lifted: the plaques carry an inset double ring (navy, then a thin white line) that reads as an enamel sign's border. The only drop shadow is a small soft one under the terminus button, removed on the navy band where a 2px white border replaces it.

### Shadow Vocabulary
- **Enamel ring** (`box-shadow: inset 0 0 0 3px #13234b, inset 0 0 0 5px rgba(255,255,255,.85)`): section plaques. The hero plaque uses 4px / 7px at 0.9 white.
- **Terminus lift** (`box-shadow: 0 4px 10px -4px rgba(0,0,0,.35)`): the booking button on light grounds only.

### Named Rules
**The Enamel Rule.** Surfaces do not float. A sign gets a printed inner border, never an ambient card shadow.

## Shapes

Round-capped and pill-shaped, like transit hardware. Tracks are 10px bars with 5px radii; stations are 36px white circles with a 4px ink ring (current stations filled ink with a white inner ring); interchanges and chips are full pills (999px). Plaques have gently rounded corners (10px, 16px for the hero), the chart panel 12px. Map tracks turn only at 45° and 90°.

## Components

### Buttons
Tactile and unmistakable, the one red thing on the screen.
- **Shape:** full pill (999px).
- **Terminus (primary):** Terminus Red ground, white 700 text at 1.1rem, padding 14px 22px 14px 16px, led by a 26px station glyph (white disc, red centre). Header variant at 0.95rem, padding 9px 16px 9px 12px, without glyph.
- **Hover / Focus:** darkens to Deep Terminus and rises 2px over 0.2s on cubic-bezier(.16,1,.3,1). Focus is the global 3px Cloud Blue outline at 3px offset.
- **Legend toggles:** line chips with a 1px rule border; hover and pressed states take an ink border on white.

### Chips
- **Line chip:** Platform Grey pill, 0.8rem 700 ink label preceded by a 12px dot in the line colour. Used for a mission's lines and for article and repo categories.
- **Tool tag:** white pill with a 1px Rule Grey outline, 0.92rem, padding 5px 14px; for technology names, uncoded.

### Cards / Containers
- **Plaque:** navy, 10px corners, enamel ring, white 700 headline; inline-block so it hugs its title.
- **Hero plaque:** navy, 16px corners, 32px padding (24px mobile), round 64px portrait with a 3px white border beside the name, role line below in Plaque Mist.
- **Chart panel:** white, 1px rule border, 12px corners, 18px padding, scrolls horizontally if narrow.

### Navigation
Sticky 64px white header with a hairline rule beneath: brand mark (a two-dot interchange pill drawn in ink) and name at left, 0.95rem Secondary Ink links that turn ink and underline on hover, the header terminus at right. Links hide under 960px.

### Network map (signature)
An inline SVG plan: 11px round-capped tracks in the four line colours, 9px-radius white stations with 3px ink rings, pill-shaped interchanges (Logbrain, Safran) with 3.5px rings, 15px 700 station labels and 12.5px tabular year labels. Tracks draw once on load (1.1s, staggered 0.1s per line, ease-out expo) only when reduced motion is not requested. Pressing a legend chip dims the other lines to 12% opacity over 0.3s; pressing it again restores the plan.

### Route and timeline
Stations threaded on a 10px ink bar. The method's last stop is the terminus: red-filled station, red title. The career timeline marks current posts with filled stations.

### Departure board
Ruled list for articles, repos and activity: 2px ink top rule, 1px rule dividers, 18px row padding, Platform Grey row hover with the trailing arrow nudging 4px right.

## Do's and Don'ts

### Do:
- **Do** assign every new item to a line and use that line's colour for its chip or bar (The Line Code Rule).
- **Do** set every section title on a navy plaque with the enamel ring.
- **Do** keep red to the booking action and route endings (The Terminus Rule).
- **Do** draw routes with 10px round-capped ink or line-colour bars and 36px ringed stations.
- **Do** use tabular numerals for years, counts and durations.
- **Do** honour prefers-reduced-motion: the track drawing is the only load animation and it switches off.
- **Do** use non-breaking spaces before French high punctuation (: ; ? !).

### Don't:
- **Don't** introduce a second typeface; weight carries hierarchy.
- **Don't** use red for errors, emphasis or decoration.
- **Don't** give surfaces ambient card shadows; depth is the enamel ring.
- **Don't** use a line colour outside its domain meaning.
- **Don't** angle tracks at anything other than 45° or 90°.
