---
version: alpha
name: Wardnet
description: A dense, technical admin interface. Warm paper surfaces, deep ink text and one emerald accent.
colors:
  primary: "#12B981"
  on-primary: "#11152B"
  accent-soft: "#E7F8F0"
  accent-soft-ink: "#0E9266"
  bg: "#F4F3EE"
  bg-elev: "#FFFFFF"
  bg-sunken: "#ECEAE2"
  bg-card: "#FFFFFF"
  line: "#E6E4DC"
  line-strong: "#D6D3C8"
  ink: "#11152B"
  ink-2: "#5B6178"
  ink-3: "#8A90A6"
  ink-4: "#ABB1C4"
  warn: "#F1B13B"
  warn-soft: "#FCEFCF"
  warn-soft-ink: "#6B4A05"
  danger: "#E5484D"
  danger-soft: "#FDE8E8"
  danger-soft-ink: "#8A1A1F"
  info: "#4D8DF6"
  info-soft: "#DDE9FE"
typography:
  label:
    fontFamily: Inter Tight
    fontSize: 0.75rem
    fontWeight: 500
    lineHeight: 1.35
    letterSpacing: 0.06em
  body:
    fontFamily: Inter Tight
    fontSize: 0.8125rem
    fontWeight: 400
    lineHeight: 1.5
  body-strong:
    fontFamily: Inter Tight
    fontSize: 0.8125rem
    fontWeight: 600
    lineHeight: 1.5
  caption:
    fontFamily: Inter Tight
    fontSize: 0.75rem
    fontWeight: 400
    lineHeight: 1.35
  micro:
    fontFamily: Inter Tight
    fontSize: 0.6875rem
    fontWeight: 500
    lineHeight: 1.3
  metric:
    fontFamily: Inter Tight
    fontSize: 2rem
    fontWeight: 600
    lineHeight: 1.05
    letterSpacing: -0.03em
  metric-unit:
    fontFamily: Inter Tight
    fontSize: 1.125rem
    fontWeight: 500
    lineHeight: 1.3
  mono:
    fontFamily: JetBrains Mono
    fontSize: 0.8125rem
    fontWeight: 400
    lineHeight: 1.5
  h1:
    fontFamily: Inter Tight
    fontSize: 1.375rem
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.02em
  h2:
    fontFamily: Inter Tight
    fontSize: 1.125rem
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: -0.01em
  h3:
    fontFamily: Inter Tight
    fontSize: 1rem
    fontWeight: 600
    lineHeight: 1.4
rounded:
  sm: 6px
  md: 10px
  lg: 14px
  xl: 20px
  full: 999px
spacing:
  pad: 18px
  row-height: 52px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    height: 34px
    padding: 0 12px
  button-default:
    backgroundColor: "{colors.bg-elev}"
    textColor: "{colors.ink}"
    height: 34px
    padding: 0 12px
  card:
    backgroundColor: "{colors.bg-card}"
    textColor: "{colors.ink}"
    rounded: "{rounded.lg}"
    padding: "{spacing.pad}"
  pill-warn:
    backgroundColor: "{colors.warn-soft}"
    textColor: "{colors.warn-soft-ink}"
    rounded: "{rounded.full}"
    padding: 3px 8px
  pill-down:
    backgroundColor: "{colors.danger-soft}"
    textColor: "{colors.danger-soft-ink}"
    rounded: "{rounded.full}"
    padding: 3px 8px
---

# Wardnet design system

## Overview

Wardnet is a self-hosted privacy gateway, and its interface should feel trustworthy and technical:
infrastructure its owner controls. Screens are dense. Paper and ink carry the weight, and emerald is a
signal. The logo and its use are in the [brand guide](packages/brand/guide.html).

This file and the shipped tokens in `packages/styles` decide how things look. The
[interface guidelines](docs/WEBUI-DESIGN-GUIDELINES.md) hold for behaviour and wording: where actions go,
empty and loading states, labels. Where they name another colour, font, size or shadow, this file wins.
The brand guide covers the logo and the voice.

The tokens above are the light theme, named as in `packages/styles`. `bg` there is `--bg`, and
`primary` and `on-primary` are `--accent` and `--accent-ink`. A change to a token changes both places.

## Colors

- **Emerald (`primary`)** is the signal colour: the mark, the one primary action, links, focus and
  switched-on controls. It is an accent, about one part to ten of ink and neutrals. Text on it is ink.
- **Paper (`bg`)** is the page, **white (`bg-card`, `bg-elev`)** the surfaces on it, and `bg-sunken` the
  recessed ones.
- **Ink** is primary text, `ink-2` secondary, `ink-3` muted text and labels, `ink-4` faint.
- **Danger** is for errors and destructive actions, **warn** for caution, **info** for information.
  A status surface pairs the `-soft` background with its own text colour.
- Text has a contrast of at least 4.5:1 against its background, and icons and marks at least 3:1 (WCAG
  AA), in both themes and without exceptions. Some shipped colours are below that, among them `ink-3`
  as text, emerald links and danger text on white. They are defects, tracked in
  [#144](https://github.com/wardnet/wardnet-design-system/issues/144).
- Charts use emerald, info, warn and `ink-3`, in that order.

The dark theme keeps the token names and changes the values under `[data-theme="dark"]` in
`packages/styles/styles.css`.

## Typography

Inter Tight for the interface and JetBrains Mono for addresses, endpoints and other identifiers.

Text takes a role through `<Text variant>` or `<Heading level>`; a role sets size, line height, weight
and colour together. A one-off uses the `size`, `weight` or `color` props, never a raw pixel size. The
roles are decided in the [typography ADR](docs/adr-typography-scale-and-roles.md).

`label` is uppercase. It is the voice of card titles, stat labels and table headers. Everything else is
sentence case.

## Layout

There is one density and no compact mode: 18px of padding inside a card and a row height of 52px.

## Elevation & Depth

Two shadows, `--shadow-card` for resting surfaces and `--shadow-pop` for overlays. A one-pixel `line`
border outlines a surface.

## Shapes

10px is the default radius, 14px for cards, 20px for bottom sheets, 6px for small items, and fully
round for pills and toggles.

## Motion & Micro-interaction

`duration-snap` is 120ms, `duration-slide` 200ms and `duration-stream` 600ms, with the easing
`cubic-bezier(0.2, 0.8, 0.2, 1)`.

## Voice & Content Strategy

Like a sharp engineer explaining something to a peer.

- Plainspoken: say what it does in words people use out loud.
- Confident, never hype: state facts and skip superlatives.
- Hand over control: their hardware, their data, their rules.
- Precise where it counts: exact and technical for setup, configuration and the command line.

## Components

`@wardnet/ui` has the components, and its Storybook shows them in use. In a form footer the primary
action is rightmost, the ghost secondary sits to its left, and a destructive action is pinned to the
left edge (`FormActions`).

## Do's and Don'ts

- Do give a view one emerald button at most: its primary action.
- Do use tokens for colour and roles for text.
- Do extend the chart colours in `styles.css` when a chart needs another; don't invent a palette.
- Don't add a text and background pair below 4.5:1, or an icon or mark below 3:1.
- Don't stretch, rotate, recolour or add effects to the logo, and don't re-typeset the wordmark.
- Don't use the open mark below 32px; use the favicon form.
