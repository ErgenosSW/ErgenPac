# Maintainer: Szymon Pilip <szymon.pilip@ergenos.dev>

pkgname=ergenpac
pkgver=1.1.0
pkgrel=1
pkgdesc='Graphical package manager and system updater for ErgenOS'
arch=('any')
url='https://github.com/ErgenosSW/ErgenPac'
license=('GPL-3.0-or-later')
depends=('ergenctl>=1.1.0.dev-9' 'ergenos-appimage>=0.2.0' 'fakeroot' 'flatpak' 'gtk4' 'libadwaita' 'pacman' 'pacman-contrib' 'pciutils' 'polkit' 'python' 'python-gobject')
makedepends=('meson')
source=("${url}/releases/download/v${pkgver}/${pkgname}-${pkgver}.tar.gz")
sha256sums=('d0432fa042f47776abbce1ad043ba70cc03c9c89c93abe7a19e60a583f8c2ad8')

build() {
  arch-meson "ErgenPac-${pkgver}" build
  meson compile -C build
}

check() {
  cd "ErgenPac-${pkgver}"
  PYTHONDONTWRITEBYTECODE=1 PYTHONPATH=src python -m unittest discover -s tests -v
}

package() {
  meson install -C build --destdir "${pkgdir}"
  install -Dm644 "ErgenPac-${pkgver}/LICENSE" \
    "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}
