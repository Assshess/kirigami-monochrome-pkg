# kirigami with monochrome ImageColors fix

Local rebuild of Arch's `kirigami` 6.32.0-1 plus the fix that is already merged
upstream in [MR !2227](https://invent.kde.org/frameworks/kirigami/-/merge_requests/2227)
(commit `473b6fcc`) but missed the 6.32.0 release. `ImageColors` returned an empty palette for
black/white/gray images, so Plasma's "accent color from wallpaper" fell back to
the color scheme's blue. Upstream bug:
https://bugs.kde.org/show_bug.cgi?id=468299

## Build and install

    makepkg -f
    sudo pacman -U kirigami-6.32.0-1.1-x86_64.pkg.tar.zst
    systemctl --user restart plasma-plasmashell

## Why this is safe to update over

- Same files as the official package (identical file list, exported symbols,
  dependencies, no install scripts, no provides/conflicts).
- Built from the exact tarball Arch's official 6.32.0-1 uses, with Arch's build
  invocation; the only difference is the upstream-merged fix.
- `pkgrel=1.1` sorts below the next official release (`6.32.0-2`, `6.33.0-1`,
  ...), so a normal `pacman -Syu` replaces this package automatically.

## When 6.33 reaches Arch

Delete this directory and use the official package; 6.33 already contains the fix.

## License

The package is licensed under LGPL-2.0-only / LGPL-3.0-only, as declared in the
`PKGBUILD`. The packaging files are provided as-is.
