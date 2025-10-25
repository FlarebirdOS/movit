pkgname=movit
pkgver=1.7.2
_gtest_ver=1.17.0
pkgrel=1
pkgdesc="The modern video toolkit"
arch=('x86_64')
url="https://movit.sesse.net/"
license=('GPL-2.0-or-later')
depends=(
    'fftw'
    'libepoxy'
)
makedepends=(
    'eigen'
    'googletest'
    'sdl2'
)
source=(https://movit.sesse.net/${pkgname}-${pkgver}.tar.gz
    https://github.com/google/googletest/releases/download/v${_gtest_ver}/googletest-${_gtest_ver}.tar.gz)
sha256sums=(00ac1f8e46c2d3e38c75cbb7a1af0a615751c158c611cb70053094b65ecfe8d5
    65fab701d9829d38cb77c14acdc431d2108bfdbf8979e40eb8ae567edf10b27c)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --disable-static
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make GTEST_DIR=${srcdir}/googletest-${_gtest_ver}/googletest
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
