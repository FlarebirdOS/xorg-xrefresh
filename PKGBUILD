pkgname=xorg-xrefresh
pkgver=1.1.0
pkgrel=1
pkgdesc="Refresh all or part of an X screen"
arch=('x86_64')
url="https://xorg.freedesktop.org/"
license=('MIT')
groups=('xorg-apps' 'xorg')
depends=(
    'glibc'
    'libx11'
)
makedepends=('xorg-util-macros')
source=(https://www.x.org/pub/individual/app/${pkgname#*-}-${pkgver}.tar.xz)
sha256sums=(29ed592d5ece35a3029004d8c46f3002f92970870a96c11e38baf7f1122b8b5f)

build() {
    cd ${pkgname#*-}-${pkgver}

    local configure_args=(
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname#*-}-${pkgver}

    make DESTDIR=${pkgdir} install
}
