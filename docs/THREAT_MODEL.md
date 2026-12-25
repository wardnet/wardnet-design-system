# Threat model

Read this before writing, reviewing or triaging code that touches access, secrets, personal data,
logging, untrusted input or network exposure. To report a vulnerability, see
[SECURITY.md](../SECURITY.md).

## What this is and where it runs

Three packages, `@wardnet/ui`, `@wardnet/styles` and `@wardnet/brand`, that the Wardnet web apps
install from GitHub Packages and bundle. The React components and stylesheets run in the browser of
whoever uses those apps, with the access the app has. The brand scripts run on a maintainer's machine
and in CI. Nothing here is a service. The Storybook is published as a static site on GitHub Pages.

## What we protect

1. The published packages: code released here runs inside signed-in Wardnet apps.
2. The ability to publish them, which is the token of the release workflow
   (`.github/workflows/release.yml`).
3. The key of the GitHub App that merges dependency updates
   (`.github/workflows/dependabot-auto-merge.yml`).
4. The published Storybook site.

## Who is trusted

- **Maintainers of this repository**, to merge and to release.
- **The app that uses a component**, with the values it passes in. It checks links and other data that
  came from somebody else before passing them.
- **A dependency, once added.** Adding one means vetting it. After that it is trusted in every job,
  its install scripts included, and publishing jobs included.
- **The owner's own tools**, such as `gt`, `lydite` and `agentic-toolkit`.

Pull requests, forks, issue text and anything fetched from the network are not trusted. Trust in a
party does not extend to the content of a change under review. That is untrusted whoever wrote it.

## Untrusted input

| Input                                | Enters at                                   | Before it is used                                                                |
| ------------------------------------ | ------------------------------------------- | -------------------------------------------------------------------------------- |
| The code of a pull request           | `.github/workflows/ci-build.yml`            | built with a token that can only read                                            |
| A pull request comment               | `.github/workflows/gt-lydite-clearance.yml` | the default branch's copy of the workflow handles it, never the pull request's   |
| Text an app passes to a component    | `packages/ui/src`                           | rendered by React, which escapes it; no component injects raw HTML               |
| Fonts fetched while outlining a logo | `packages/brand/assets/tools/build-svg.js`  | fetched only when the committed copy in `packages/brand/assets/fonts` is missing |

## Logs, errors and telemetry

A component never logs and never sends telemetry. What an app logs is covered by that app's rules.
The brand scripts print file names and errors to the terminal.

Anything in this repository that does write a log, CI included, follows these rules:

- Opaque internal IDs may be logged. A method that takes an ID assumes the ID is opaque, so passing an
  email address or a name as one is the caller's error.
- Request and user objects may be logged only when redacted.
- Credentials, session and reset tokens and contact details, email addresses included, never are.

## Mechanisms to reuse

- **Components** never fetch, store or log anything and never insert raw HTML, so text an app passes in
  stays text. A change that adds one of these to `packages/ui/src` is a finding.
- **Stored secrets** are used only through a GitHub environment that is protected to `main`. The token
  GitHub gives each job is not a stored secret.
- **The App key** is a secret of the `gt-bot` environment. The job that reads it accepts runs of this
  repository only, never a fork's.
- **Dependencies** install with `yarn install --immutable`, so CI uses what `yarn.lock` pins, and
  Dependabot proposes a release only after its cooldown (`.github/dependabot.yml`).
- **Logos** used by the apps are the outlined files in `packages/brand/assets/dist`, which load
  nothing from another host.

## Accepted risks

| Risk                                                                   | Why it is accepted                            | Holds as long as                                                                  |
| ---------------------------------------------------------------------- | --------------------------------------------- | --------------------------------------------------------------------------------- |
| CI runs the owner's own tools at moving versions                       | they have the same owner as this repository   | the owner stays the same, and every third-party action or download is pinned      |
| Minor and patch dependency updates merge without a person reading them | the wait gives a bad release time to be found | the waiting period and the passing checks stay, and a major update needs a person |
| A dependency's install scripts run in every job                        | a dependency is vetted when it is added       | every new dependency is vetted before it is added                                 |

## Judging a finding

1. Does the attacker it needs already hold a trusted position above, without going through a change
   under review? Then it is a correctness bug at most, not a vulnerability.
2. Does untrusted input reach something it can harm, without the handling stated above? Then it is a
   vulnerability.
3. Is its whole harm an accepted risk, under the stated condition? Then it is settled.
4. Is it not covered here? Say so, and judge it on its own.
