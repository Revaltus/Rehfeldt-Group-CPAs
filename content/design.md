<!-- Fonts: https://fonts.googleapis.com/css2?family=DM+Serif+Display:wght@400;500;700&family=Public+Sans:wght@400;500;700&family=Lora:wght@400;500;700&display=swap · body-sha256:29cc1d10b725b9137f31c4851cc90e7da8affdf12f3312844ab250c1d7625f32 -->
---
version: alpha
name: "Rehfeldt Group CPAs"
description: "Design system for the Rehfeldt Group CPAs website rebuild."
colors:
  primary: "#46282b"
  secondary: "#f1e4d6"
  complementary: "#e6c98f"
  action: "#1d6b63"
  near-black: "#2b1d1c"
  near-white: "#fbf6ee"
  on-action: "#fbf6ee"
  on-primary: "#fbf6ee"
typography:
  h1:
    fontFamily: "DM Serif Display"
    fontSize: "3rem"
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: "-0.02em"
  h2:
    fontFamily: "DM Serif Display"
    fontSize: "2rem"
    fontWeight: 700
    lineHeight: 1.2
  body-md:
    fontFamily: "Public Sans"
    fontSize: "1rem"
    lineHeight: 1.6
  body-sm:
    fontFamily: "Public Sans"
    fontSize: "0.875rem"
  label-caps:
    fontFamily: "DM Serif Display"
    fontSize: "0.75rem"
    letterSpacing: "0.08em"
rounded:
  none: "0px"
  sm: "4px"
  md: "8px"
  lg: "16px"
  pill: "4px"
spacing:
  xs: "4px"
  sm: "8px"
  md: "16px"
  lg: "24px"
  xl: "48px"
  2xl: "96px"
components:
  button-primary:
    backgroundColor: "{colors.action}"
    textColor: "{colors.on-action}"
    typography: "{typography.label-caps}"
    rounded: "{rounded.pill}"
    padding: "12px 24px"
  button-primary-hover:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.near-white}"
  button-secondary:
    backgroundColor: "{colors.near-white}"
    textColor: "{colors.primary}"
    rounded: "{rounded.pill}"
    padding: "12px 24px"
  card:
    backgroundColor: "{colors.near-white}"
    rounded: "{rounded.md}"
    padding: "{spacing.lg}"
  link:
    textColor: "{colors.action}"
  badge:
    backgroundColor: "{colors.complementary}"
    textColor: "{colors.near-white}"
    rounded: "{rounded.sm}"
    padding: "4px 8px"
  hero:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.near-white}"
    padding: "{spacing.2xl} {spacing.lg}"
  footer:
    backgroundColor: "{colors.near-black}"
    textColor: "{colors.near-white}"
---

## Overview

Rehfeldt Group CPAs in Bradenton, FL founded 1996 should feel **None**.

Visual direction is editorial: considered hierarchy, a comfortable measure, room for long reads.

## Voice & Tone

**Tone:** approachable, reassuring, plain-spoken, professional, supportive.

**Shift:** reads today as Friendly, plain-spoken and reassuring, with copy that focuses on taking stress and hassle off the client's plate. Phrases to use: "fiduciary" (on Trust & Estate content), "Trust & Estate Planning Services", "financial statements". Phrases to avoid: "compiled" (for financial statements), "Business Foundation Services", "Business Management Services", "Greater Tampa" used on its own.; the rebuild should move toward None.

## Colors

The palette is rooted in **primary #46282b** as the structural primary and **action #1d6b63** as the action color used sparingly for CTAs. Near-black (#2b1d1c) and near-white (#fbf6ee) provide high-contrast surface pairings. The complementary accent (#e6c98f) is reserved for badges and visual punctuation — never large fills.

## Typography

DM Serif Display for headlines, Public Sans for body copy, Lora as the accent face (emphasis words, numerals). Headlines use the serif display treatment.

## Layout

Spacing scale is **balanced**: 16px unit, 48px section gutter, 96px between major sections. Default for marketing layouts. Container max-width 1200px. Single-column on mobile, two-column at md+.

## Elevation & Depth

Use navy-tinted shadows, not pure black. At rest: `0 1px 2px rgba(0, 59, 113, 0.08)` for cards. On hover or raised state: `0 8px 24px rgba(0, 59, 113, 0.12)`. Avoid deep drop shadows; the system reads as flat-with-lift, not skeuomorphic.

## Shapes

Sharp 4px corners throughout signal precision and tradition. Buttons share the same 4px radius — no pill shapes. Badges always use the smallest scale (4px) for typographic anchoring.

## Components

Button-primary is the action color with on-action text and pill (or roundness-scaled) corners. On hover it shifts to the primary color. Button-secondary inverts: white surface, primary text, same shape. Cards sit on near-white with a soft navy-tinted shadow. Links use the action color and are always underlined within body copy. Badge uses the complementary accent at the smallest radius. Hero blocks fill with the primary color and use the largest spacing scale. The Client Center (`data-block="client-center"`) is a header-triggered modal of grouped external-portal link tiles on card surfaces — style it to match cards and the primary accent.

## Do's and Don'ts

**Do**
- Use the action color for one CTA per screen
- Give long-form pages room: considered hierarchy and a comfortable measure
- Keep the serif headline treatment consistent across pages
- Pair CTAs against high-contrast backgrounds

**Don't**
- Don't put the action color on the primary background
- Don't use generic black shadows
- Don't introduce a third heading font

## Design direction

The current look was set in the Design Studio: **Mahogany & Honey Editorial** — A warm, calm, library-quiet look: mahogany structure, honey light and one steady teal button.

- Palette: mahogany #46282b structure, blush-cream surfaces, honey accents for badges, rules and banner edges, spruce-teal action. Teal is reserved for the single CTA per screen.
- Type: DM Serif Display headlines with Public Sans body and a Lora italic accent word and numerals. Serif headline style and mono small-caps eyebrows give a ledger-and-letterhead feel.
- Hero (dramatic scale): kicker led by a short teal hairline, and the side image framed square with a hard honey offset block-shadow and a warm mahogany-to-honey duotone grade.
- Service cards: honey top edge, italic-serif 1/2/3 numerals in each card corner, square corners, and a hover that turns the edge teal with a mahogany-tinted lift.
- CTA banner (centered layout): mahogany band with a honey top rule, an italic-serif headline and a cream outline ring around the teal button so it stays visible on the dark ground.
- Structure: inverted mahogany nav, sharp buttons, elevated mahogany-tinted card shadows, and a split FAQ (heading left, questions right).
