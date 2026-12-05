---
name: "prady. portfolio"
specVersion: "alpha"
colors:
  surface: "#FFFFFF"
  ink: "#1A1A1A"
  primary: "#B3263A"
  primary-tint: "#F3D6DA"
  sand: "#E9E3D6"
  teal: "#0F766E"
  pencil: "#6A655C"
  body: "#45413A"
  headline: "#333333"
  dim: "#A39D90"
  line: "#DDD6C8"
  white: "#FFFFFF"
typography:
  display:
    fontFamily: "Inter"
    fontWeight: 600
    letterSpacing: "-0.03em"
  body:
    fontFamily: "Inter"
    fontWeight: 400
  wordmark:
    fontFamily: "Inter"
    fontWeight: 800
    letterSpacing: "-0.045em"
  voice:
    fontFamily: "Shantell Sans"
  note:
    fontFamily: "Caveat"
  button:
    fontFamily: "Caveat Brush"
rounded:
  xs: 4px
  sm: 8px
  md: 14px
  lg: 18px
  xl: 28px
  full: 999px
components:
  button-primary:
    backgroundColor: "{colors.primary-tint}"
    textColor: "{colors.ink}"
---

# prady. design system (`DESIGN.md`)

The identity grows from the full stop in the wordmark: find the system, then make the point.

## Normative tokens

- **Surface:** Paper `#FFFFFF`. A deliberate brand colour (warm paper, like a sketchbook page), not a default.
- **Ink:** `#1A1A1A` for text, outlines and the wordmark.
- **Point Red:** `#B3263A`, about 3% of any layout. One red point per view: a full stop, a node, a marker, a bullet or a brush highlight.
- **Teal:** `#0F766E`, only for product screens, data and AI notes.
- **Sand:** `#E9E3D6` for bands that sit back.
- **Type:** Inter for display (600) and body (400). Shantell Sans for notes and captions. Caveat Brush for buttons only.
- **Texture:** dot grid and ruled paper drawn as SVG patterns, never gradient washes.
- **Corner radius scale:** 4, 8, 14, 18, 28 and 999 px.

## Rules

- No rows of identical rounded cards: facts are a ticket strip, numbers live in sentences, quotes are torn notes, lists are ruled.
- One hand-drawn figure per story beat, never decorative.
- No em dashes, no exclamation marks, no invented numbers.

## Build rules (apply to every UI build)

- **Nested corners:** inner radius = outer radius minus the padding between them.
- **Borders:** alpha colours, not solid hex, e.g. `rgb(0 0 0 / 0.12)`, so they blend into whatever sits behind.
- **Palettes:** define colours in OKLCH, not HSL, so equal lightness looks equal.
- **Gradients:** always interpolate in OKLCH, e.g. `linear-gradient(90deg in oklch, blue, orange)`.
- **Icons:** stroke width matches the weight of the label beside them.
- **Carousels:** fade both edges with `mask: linear-gradient(90deg, transparent, black 15% 85%, transparent)`.
- **Icon swaps:** blur the outgoing icon while it fades (`filter: blur(4px)`).
- **Dark mode:** depth comes from lighter surfaces, not shadows.
- **Full-screen sections:** `100dvh`, never `100vh`.
- **Product photos on white:** `mix-blend-mode: multiply` so the white drops out.
