# Local rebuild of Arch's kirigami with a fix for monochrome wallpapers
# (ImageColors returned an empty palette for grayscale images).
# Upstream bug: https://bugs.kde.org/show_bug.cgi?id=468299
#
# Source is pinned to the exact commit Arch's official kirigami 6.31.0-1 was
# built from (the original 6.31.0 release, before the textFormat revert that
# KDE re-spun into the current tarball). Using the re-spun tarball would
# remove the textFormat property from several delegates, differing from the
# installed official package in more than this fix.
#
# pkgrel is "<official>.1" so any official update replaces this package.
# When the fix is merged upstream, delete this directory and use the official package.
# To rebase onto a new official release: bump pkgver/pkgrel, set _commit to the
# commit in Arch's PKGBUILD source (or the release tag), and drop the patch if merged.
pkgname=kirigami
pkgver=6.31.0
pkgrel=1.1
_commit=e9a24984bc69fb6bac64ac6fff68cdd7b5f50a76
pkgdesc='A QtQuick based components set (with monochrome ImageColors fix)'
arch=(x86_64)
url='https://develop.kde.org/products/frameworks/'
license=(LGPL-2.0-only LGPL-3.0-only)
depends=(glibc libgomp libstdc++ qt6-base qt6-declarative qt6-svg)
makedepends=(git extra-cmake-modules qt6-shadertools qt6-tools)
groups=(kf6)
options=(!debug)
source=("git+https://invent.kde.org/frameworks/kirigami.git#commit=$_commit"
        "0001-ImageColors-Support-monochrome-images.patch")
sha256sums=('SKIP'
            'SKIP')

prepare() {
  cd "$pkgname"
  # KDE's CMake defaults to an unoptimized Debug build inside a git checkout,
  # which would also change the installed cmake target file names. The official
  # package builds from a tarball (no .git), so mimic that.
  rm -rf .git
  patch -Np1 -i "$srcdir/0001-ImageColors-Support-monochrome-images.patch"
}

build() {
  # Same invocation as Arch's official package (build type left undefined).
  cmake -B build -S "$pkgname" \
    -DBUILD_TESTING=OFF
  cmake --build build -j"$(nproc)"
}

package() {
  DESTDIR="$pkgdir" cmake --install build
}
