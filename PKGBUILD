pkgname=swig
pkgver=4.3.1
pkgrel=1
pkgdesc="Generate scripting interfaces to C/C++ code"
arch=('x86_64')
url="http://www.swig.org/"
license=('GPL-3.0-or-later'
    'LicenseRef-BSD-Arizona'
    'LicenseRef-BSD-Chicago'
    'LicenseRef-BSD-Utah-California'
)
depends=(
    'gcc-libs'
    'glibc'
    'pcre2'
    'zlib'
)
source=(https://downloads.sourceforge.net/${pkgname}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(44fc829f70f1e17d635a2b4d69acab38896699ecc24aa023e516e0eabbec61b8)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install

    install -vdm755 ${pkgdir}/usr/share/doc/${pkgname}-${pkgver}
    cp -v -R Doc -T ${pkgdir}/usr/share/doc/${pkgname}-${pkgver}
}
