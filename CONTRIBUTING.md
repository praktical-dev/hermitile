# Contributing to HermiTile

Bug reports and pull requests are welcome. This file is for developers. Users start with the
[README](README.md).

## Set up

Node 24 and VS Code. Then:

```bash
npm install
npm run dev     # esbuild watch; press F5 in VS Code to launch an Extension Development Host
```

## The code

Three tiers. The dependency rule is enforced by `eslint-plugin-boundaries`, so `npm run check`
fails if you cross it.

```
src/
  domain/         presets, the layout planner, history; no dependencies
  application/    use cases and ports (CommandRunner, HistoryStore, PresetSource)
  presentation/   host/: the VS Code adapters, picker, status bar
  extension.ts    composition root
```

- Only `presentation/host` and `extension.ts` may import `vscode`.
- A layout is a list of built-in VS Code commands, planned by `LayoutPlanner` and run in order.
  VS Code can't report the current layout back, so every plan has to reach the same place from
  any starting state. Read the comments in `LayoutPlanner` before changing the order.

## Test

```bash
npm run check   # TypeScript + ESLint
npm test        # Vitest: the planner's command sequences and the use cases
npm run e2e     # a real VS Code in Docker on a virtual display (xvfb)
```

`npm run e2e` is the only test that shows a layout really happened, and that a shortcut pressed
inside a terminal reaches VS Code. It needs Docker, and nothing opens on your screen. It pins the
VS Code version you have installed and loads GitHawk next to HermiTile.

`npm run e2e:mac` runs the same tests in a VS Code window on macOS. It takes the keyboard, so
leave the machine alone while it runs. `npm run e2e:mac:real` also loads every extension you
have installed, to catch keybinding conflicts.

To try a build in your own VS Code: `npm run install:local`.

## Pull requests

1. Branch from `main` (`feature/<what>` or `fix/<what>`).
2. Keep `npm run check`, `npm test` and `npm run e2e` green.
3. Describe user-facing changes under **Unreleased** in [CHANGELOG.md](CHANGELOG.md).
4. Open a pull request. CI runs the same checks, plus the end-to-end tests and GitGrit, which
   checks the change against our engineering standards. All of them must pass before a merge.

## Releases

Both channels start from a tag; a merge to `main` runs CI and GitGrit and publishes nothing.

- **Pre-release:** a maintainer pushes the tag `vX.Y.N` (N > 0, on `package.json`'s `X.Y`
  line), which publishes `X.Y.N` to the VS Code Marketplace and Open VSX, on the pre-release
  channel.
- **Stable:** a maintainer bumps `package.json` to `X.Y.0`, moves the changelog's Unreleased
  section under that version, merges it, and pushes the tag `vX.Y.0`. Stable versions also
  get a GitHub Release.

A tag that isn't higher than every version already published is refused before anything is
built.

A published version can't be withdrawn, only replaced by a newer one.
