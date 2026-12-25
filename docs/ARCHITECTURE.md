# Architecture

Read this before moving a module boundary, adding a dependency between packages or adding a package.
How things look is in [DESIGN.md](../DESIGN.md).

## Overview

A yarn workspace of three packages that give every Wardnet web surface the same look: design tokens and
stylesheets, React components built on them, and the brand assets. The apps that use them live in other
repositories and install released versions from GitHub Packages. Each package is versioned on its own.

## Code map

```mermaid
flowchart TD
  brand["@wardnet/brand: logos, fonts, brand guide"] -->|logos, at build time| ui
  styles["@wardnet/styles: tokens, theme, typography"] -->|CSS variables and classes| ui
  ui["@wardnet/ui: React components"] --> apps[Wardnet apps, in other repositories]
  styles --> apps
  brand --> apps
```

| Where                        | Purpose                                                                                                                                                                           | Depends on                                 |
| ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------ |
| `packages/styles`            | `src/tokens.ts` (the token values), `styles.css` (CSS variables, light and dark, and shared classes), `theme.css` (maps the variables to Tailwind), `typography.css` (text roles) | the two font packages                      |
| `packages/ui/src/primitives` | single controls: buttons, fields, overlays, text                                                                                                                                  | `@wardnet/styles`, Radix, `cmdk`           |
| `packages/ui/src/components` | compositions and brand pieces: `Logo`, `FormActions`, `Toaster`                                                                                                                   | the primitives, `@wardnet/brand`, `sonner` |
| `packages/ui/.storybook`     | the Storybook, published as the reference people read                                                                                                                             | all three packages                         |
| `packages/brand`             | `assets/src` (editable logos), `assets/dist` (outlined logos to ship), `assets/tools` (the scripts), `guide.html` (the brand guide)                                               | nothing in this repository                 |
| `.design-sync`               | configuration that copies the design system into Claude Design                                                                                                                    | the built `@wardnet/ui` and its Storybook  |

`packages/ui/src/index.ts` is the whole public interface of `@wardnet/ui`: what it does not export is
internal.

## Invariants

- **Invariant:** `@wardnet/ui` depends on no Wardnet client library or app code. Components that know the
  product belong in `@wardnet/web`, in another repository. (`packages/ui/src/index.ts`)
- **Invariant:** the type scale has the same values in `tokens.ts`, `styles.css` and `theme.css`, all in
  `packages/styles`; a change reaches all three. ([ADR](adr-typography-scale-and-roles.md))
- **Invariant:** text role classes stay in `@layer components` and inside `:where()`, so a colour utility
  or a size helper always wins over them. ([ADR](adr-typography-scale-and-roles.md))
- **Invariant:** the `Text` and `Heading` components carry no CSS. They name the classes of
  `@wardnet/styles`. ([ADR](adr-typography-scale-and-roles.md))
- **Invariant:** `@wardnet/ui` bundles only its own source. A runtime or peer dependency is listed as
  external. (`packages/ui/vite.config.ts`)
- **Invariant:** `sonner` is an implementation detail. Apps import the toaster and `toast` from
  `@wardnet/ui`. (`packages/ui/src/components/Toaster.tsx`)
- **Invariant:** files in `packages/brand/assets/dist` are generated from `packages/brand/assets/src` by
  the package's build, never edited. ([README](../README.md))
- **Invariant:** a component never fetches or stores data, logs, or inserts raw HTML. It draws what the
  app passes in, and the app checks any link first.
- **Invariant:** a release is the merge of toleo's release pull request on `main`, never a pushed tag.
  This repository does not meet it yet: a pushed package tag publishes today, and
  [#145](https://github.com/wardnet/wardnet-design-system/issues/145) tracks the change.

## Boundaries

The packages leave through GitHub Packages and the Storybook through GitHub Pages. What crosses each
and who is trusted is in the [threat model](THREAT_MODEL.md).

## Cross-cutting concerns

- **Theming**: components read CSS variables. `data-theme="dark"` on an ancestor switches them, and the
  app sets it; there is no React theme provider.
- **Styles**: component styles are CSS modules compiled into one `ui.css`. The consumer loads
  `@wardnet/styles` as well.
- **Checks**: there is no test suite. CI builds every package and type-checks it, and the Storybook
  stories are how a component is looked at.
- **Releases**: a change that should ship carries a changeset. The steps are in the
  [README](../README.md#release).
- **Generated workflows**: the files that say "Managed by gt" are rendered from `.gt-repo.yaml`.

## What this is not

- Not an app, and not the home of components tied to Wardnet's data or sign-in.
- Not a charting library: `Sparkline` draws a plain line, and charts with axes are built in the apps.
