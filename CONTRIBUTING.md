# Contributing to Helium

This repository contains Helium's shared Chromium patches and source files,
resources, development tooling, and Linux build/packaging files under
`platforms/linux/`. macOS and Windows packaging and build environments remain
in their platform repositories:

- [Helium for macOS](https://github.com/imputnet/helium-macos)
- [Helium for Windows](https://github.com/imputnet/helium-windows)

The same contribution guidelines apply to those platform repositories.

## Before you start

### General

- For Linux-specific issues or features, work in `platforms/linux/`. For
  macOS or Windows packaging issues, use the related platform repository.
- Do not use AI to generate issue or PR descriptions. You will get banned
  for spam without review. We want contributions from people, not bots.

### Issues

- Search existing issues before opening a new bug report or feature request.
- When creating an issue, please follow the template and be as specific
  as possible.
- Please do not create duplicate issues. We reserve the right to ban you
  for repeatedly wasting our time through ignorance.

### Contributions

- For non-trivial changes, start with an issue and wait until a maintainer
  confirms the bug or agrees that the feature should be implemented.
- If an issue you want to work on is stale, mention an active maintainer
  and show your intent to contribute.
- Please do not use AI for contributing if you don't fully understand its
  output. We will permanently ban you if you spam our repos with AI slop.

## Development
Linux build and development instructions are in
[`platforms/linux/README.md`](platforms/linux/README.md). macOS is also a
recommended development environment for community contributions.

[> See development docs in macOS repo][macos-guide]

## Working with patches

Changes to existing Chromium files are maintained as quilt patches
applied on top of Chromium. Files that Helium adds live in `chromium/`
instead, at the same path they have in the Chromium source tree.

- Don't edit files in `patches/` directly unless you know exactly what
  you're doing.
- Make code changes in the Chromium source tree, then refresh the
  affected patch.
- Keep patch ordering and ownership intact.
- Edit files in `chromium/` directly. Patches in this repository must not touch
  them, and new Helium-authored files go to `chromium/`, not into a patch.
- Every patch applies on every platform. Keep platform-specific changes in
  `patches/helium/<platform>/` and gate them with `is_mac`, `is_linux` or
  `is_win` in GN, and `BUILDFLAG(IS_MAC)` and the like in code, unless the
  file is only built on that platform.
- Linux build and packaging files live in `platforms/linux/`. Keep OS-specific
  Chromium changes in the corresponding `patches/helium/<platform>/` directory.
- Files added by ungoogled-chromium patches stay in their patches.
- Code vendored from brave-core lives in `chromium/brave/`, with Helium's
  changes applied. Update it with `devutils/import_brave.py`, which merges
  upstream changes into each file.
- Follow the existing vendor grouping under `patches/` unless maintainers
  ask for something different.

For Linux development, load the helper from the repository root:

```bash
source platforms/linux/scripts/dev.sh
```

Then use `he` to list the available build and patch commands. The Linux
development guide covers the full workflow. macOS and Windows platform work
continues to use the tooling in their respective repositories.

## Code style

- Follow Chromium style and conventions.
- Prefer existing Chromium or Helium patterns over introducing new abstractions.
- Keep changes focused and minimal.
- Proofread surrounding code before submitting.
- When adding new Helium-authored files to the Chromium tree, include the Helium
  copyright header used in other files in `chromium/`.
- Refer to existing Helium patches for guidance if necessary.

## Git style

### Clean commit messages

We use commit titles that are similar to [Linux Kernel Style][linux-style],
but with a more flexible scope-first format. And without the email prefix,
obviously.

Examples of titles from recent history as of writing:

```
- helium/ui/layout: add a ⌘+S shortcut to toggle vertical tabs
- helium/ui/pdf-viewer: fix stuck width when sidebar's collapsed
- deps: update ublock to 1.70.0
- merge: update to chromium 146.0.7680.75
- helium/core/keyboard-shortcuts: update command state correctly
```

The part before the colon should describe the area being changed (scope),
and the part after the colon should explain the change itself.

1. Pick the most helpful scope for the change.
1. Do not use generic scopes like "feat" or "chore".
1. Keep titles specific and meaningful rather than generic.
1. If the change needs extra context, add a body explaining why it was
   made and what changed.

Make sure that the title is 65 chars long or shorter. This is needed for
squash merging with a PR reference, so that the total length is 72 chars
or under.

72 is a common length limit before the title gets wrapped into the body
in most places (such as GitHub). For example, this final commit title is
exactly 72 characters long:

```
helium/ui/customize: add change wallpaper button, fix visibility (#1053)
```

If a multi-commit pull request contains uninformative or malformed commit
titles, maintainers will ask you to rewrite them before review/merge.

### Clean commit history

Keep branch history tidy before opening a pull request.

- If your changes are big, split them into several commits with a smaller scope.
- If you find a bug in an unmerged commit, prefer folding the fix into the
  commit that introduced it.
- Use interactive rebase extensively to maintain a clean and readable commit
  history in your branch.
- Use `git commit --amend` when fixing the latest commit.
- Use `git commit --fixup=<hash>` for older commits, then squash during an
  interactive rebase.
- Use `git cherry-pick <hash>` for single-commit changes if a rebase is
  too complex.
- If you rewrite commits that were already pushed, force push the branch with
  `git push -f` or alike.

This keeps the branch history easier to review, bisect, and revert.

## Pull requests

Before opening a pull request, make sure that:

- The change is tied to an approved feature request or confirmed bug.
- The branch builds and runs without issues and has been thoroughly tested.
  Otherwise, the pull request is marked as draft.
- The pull request description clearly explains the change scope. The
  description includes visuals (screenshots, videos) if applicable.
- You mention which platforms you tested on.
- The branch is rebased on `main`, or at least the latest Chromium milestone.

Small and focused pull requests are much easier to review. Please split your
changes into several follow-up PRs if necessary.

## Licensing

By contributing to Helium, you agree that your changes will be licensed under
the repository's existing licensing terms.

<!-- Long referenced links -->
[macos-guide]: https://github.com/imputnet/helium-macos/blob/main/docs/building.md#development-build-and-environment
[linux-style]: https://docs.kernel.org/process/submitting-patches.html#the-canonical-patch-format
