# Linux build and packaging

Linux build scripts and packaging configuration for the Helium monorepo.
Shared browser code, Chromium patches, version files, and build utilities live
at the repository root.

## Build

From the repository root, build Helium in the Debian-based Docker environment:

```bash
platforms/linux/scripts/docker-build.sh
```

For development against a Chromium source checkout, use:

```bash
platforms/linux/scripts/docker-build.sh -c
```

The build tree and download cache are written to `build/linux/`.

## Development

Load the Linux development helpers from the repository root:

```bash
source platforms/linux/scripts/dev.sh
he setup
he build
he run
```

Run `he` to list available commands. New Chromium source files go in the
root `chromium/` overlay. Changes to existing Chromium files are maintained
as patches in the root `patches/` directory; see the root
[contribution guide](../../CONTRIBUTING.md).

## Package

After building, create the Linux tarball and AppImage with:

```bash
platforms/linux/package/docker-package.sh
```

Artifacts are written to `build/linux/release/`. Set `MAKE_DEB=1` to also
create a Debian package.
