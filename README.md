# kirigami with monochrome ImageColors fix

Local rebuild of Arch's `kirigami` 6.31.0-1 plus one patch:
`ImageColors` returned an empty palette for black/white/gray images, so Plasma's
"accent color from wallpaper" fell back to the color scheme's blue.
Upstream bug: https://bugs.kde.org/show_bug.cgi?id=468299

## Build and install

    makepkg -f
    sudo pacman -U kirigami-6.31.0-1.1-x86_64.pkg.tar.zst
    systemctl --user restart plasma-plasmashell

## Why this is safe to update over

- Same files as the official package (identical file list, exported symbols,
  dependencies, no install scripts, no provides/conflicts).
- Source is pinned to the exact commit the official 6.31.0-1 was built from, so
  nothing besides `src/imagecolors.{cpp,h}` differs.
- `pkgrel=1.1` sorts below the next official release (`-2`, or a new `pkgver`),
  so a normal `pacman -Syu` replaces this package automatically.

## When the fix is merged upstream

Delete this directory; the official package will contain it.
