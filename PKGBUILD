# Local rebuild of Arch's kirigami with the monochrome ImageColors fix that is
# already merged upstream (commit 473b6fcc, MR !2227) but missed the 6.32.0
# release. Upstream bug: https://bugs.kde.org/show_bug.cgi?id=468299
#
# Source is the exact tarball Arch's official 6.32.0-1 was built from, and the
# build invocation matches Arch's PKGBUILD, so the only difference from the
# official package is the fix itself.
#
# pkgrel is "<official>.1" so any official update (6.32.0-2, 6.33.0-1, ...)
# replaces this package automatically. When 6.33 reaches Arch, delete this
# directory and use the official package.
pkgname=kirigami
pkgver=6.32.0
pkgrel=1.1
pkgdesc='A QtQuick based components set (with monochrome ImageColors fix)'
arch=(x86_64)
url='https://develop.kde.org/products/frameworks/'
license=(LGPL-2.0-only LGPL-3.0-only)
depends=(glibc libgomp libstdc++ qt6-base qt6-declarative qt6-svg)
makedepends=(extra-cmake-modules qt6-shadertools qt6-tools)
groups=(kf6)
options=(!debug)
source=("https://download.kde.org/stable/frameworks/${pkgver%.*}/$pkgname-$pkgver.tar.xz"
        "0001-ImageColors-Support-monochrome-images.patch")
sha256sums=('1cb13ef3ad1885726c383bcd1a35c494db3e9c2cf87b49398ea34d63129cf6d7'
            'SKIP')

prepare() {
  cd "$pkgname-$pkgver"
  patch -Np1 -i "$srcdir/0001-ImageColors-Support-monochrome-images.patch"
}

build() {
  # Same invocation as Arch's official package.
  cmake -B build -S "$pkgname-$pkgver" -DBUILD_TESTING=OFF
  cmake --build build -j"$(nproc)"
}

package() {
  DESTDIR="$pkgdir" cmake --install build
}
