pkgname=libunistring
pkgver=1.4.1
pkgrel=2
pkgdesc="Library for manipulating Unicode strings and C strings"
arch=('x86_64')
url="https://www.gnu.org/software/libunistring/"
license=(
    'GPL-2.0-or-later'
    'LGPL-3.0-or-later'
)
depends=('glibc')
source=(https://ftp.gnu.org/gnu/${pkgname}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(67d88430892527861903788868c77802a217b0959990f7449f2976126a307763)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --disable-static
        --docdir=/usr/share/doc/${pkgname}-${pkgver}
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
