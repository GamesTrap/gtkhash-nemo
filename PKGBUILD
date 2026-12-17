# Maintainer: Jan "GamesTrap" Schürkamp <gamestrap at web dot de >
# Contributor: Sam Burgos < santiago dot burgos1089 at gmail dot com >
# Contributor: carstene1ns <arch carsten-teibes de> - http://git.io/ctPKG
# Contributor: Jan Böhringer <janboe@gmail.com>
# Contributor: Frédérik Paradis <fredy_14@live.fr>
# Contributor: GI_Jack <GI_Jack@hushmail.com>

pkgname=gtkhash-nemo
pkgver=2.1
pkgrel=1
pkgdesc="A GTK+ utility for computing message digests or checksums (Gtkhash with Thunar filemanager plugin)"
arch=('x86_64')
url="https://github.com/gtkhash/gtkhash"
license=('GPL')
depends=(
    'dconf'
    'gtk3'
    'libb2'
    'libgcrypt'
    'nemo'
    'nettle3'
)

makedepends=(
    'appstream-glib'
    'intltool'
    'librsvg'
    'meson'
    'xdg-utils'
)
provides=(
  gtkhash
  ${pkgname}
)
conflicts=(
  gtkhash
  gtkhash-caja
  gtkhash-nautilus
  gtkhash-thunar
)
source=("${url}/releases/download/v$pkgver/gtkhash-$pkgver.tar.xz")
sha256sums=('0006b9b5fb93b711c07d189a1e18fecb248e3c78d76aae3b09aa489cd346eff1')

prepare() {
  mkdir -p plugins
}

build() {
  export PKG_CONFIG_PATH=/usr/lib/nettle3/pkgconfig

  arch-meson "gtkhash-$pkgver" build \
    -Dnettle='true' \
    -Dbuild-caja='false' \
    -Dbuild-nautilus='false' \
    -Dbuild-nemo='true' \
    -Dbuild-thunar='false'
  meson compile -C build
}

check() {

  desktop-file-validate build/data/applications/*.desktop
  #appstream-util validate-relax --nonet build/data/appdata/*.appdata.xml
  #appstream-util validate-relax --nonet build/data/metainfo/*.metainfo.xml
}


package() {

  meson install -C build --destdir "$pkgdir"

  install -Dm644 build/data/metainfo/org.gtkhash.nemo.metainfo.xml -t \
    "$pkgdir/usr/share/metainfo/"
#  install -Dm644 plugins/nemo/extensions-3.0/libgtkhash-properties-nemo.so -t \
#    "$pkgdir/usr/lib/nemo/extensions-3.0/"
}
