# @kud/segment-cli

## 0.3.0

### Minor Changes

- 5b13540: Upgrade to commander 15 and chalk 6. Node 22.12 or later is now required.

### Patch Changes

- f5ad8ad: Upgrade to Ink 8 and React 19.3. `@kud/segment-ink` keeps accepting Ink 7 or 8 as a peer; the CLI now ships on Ink 8.
- Updated dependencies [e051d36]
- Updated dependencies [f5ad8ad]
  - @kud/segment-ink@0.1.2

## 0.2.1

### Patch Changes

- Updated dependencies [7f657f6]
  - @kud/segment-ink@0.1.1

## 0.2.0

### Minor Changes

- 88b798a: Running `segment` with no subcommand now opens an interactive browser for
  sources, destinations and the destination catalog, built on the new
  `@kud/segment-ink`. Ink and React are loaded through a dynamic import, so
  one-shot commands like `segment sources list` do not pay for them.

  Adds `--mock` to explore the interface with fixture data and no credential, and
  `--screen <name>` to open directly on a screen (`--screen list` prints the
  names). Piping the bare command now refuses with guidance instead of an uncaught
  raw-mode stack trace.

## 0.1.1

### Patch Changes

- 1a8f734: Add a per-package README so each package renders documentation on npm. The
  monorepo's root README is not included in package tarballs, so both packages
  published with a blank registry page.
- Updated dependencies [1a8f734]
  - @kud/segment@0.1.1
