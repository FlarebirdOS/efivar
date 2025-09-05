pkgname=efivar
pkgver=39
pkgrel=1
pkgdesc="Tools and libraries to work with EFI variables"
arch=('x86_64')
url="https://github.com/rhboot/efivar"
license=('LGPL-2.1-or-later')
depends=('glibc')
source=(https://github.com/rhboot/efivar/archive/${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(c9edd15f2eeeea63232f3e669a48e992c7be9aff57ee22672ac31f5eca1609a6)

build() {
    cd ${pkgname}-${pkgver}

    make CC="${CHOST}-gcc" ENABLE_DOCS=0
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} ENABLE_DOCS=0 LIBDIR=/usr/lib64 install

    install -vm644 docs/efivar.1 -Dt ${pkgdir}/usr/share/man/man1
    install -vm644 docs/*.3      -Dt ${pkgdir}/usr/share/man/man3
}
