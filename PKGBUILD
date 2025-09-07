pkgname=libdrm
pkgver=2.4.125
pkgrel=1
pkgdesc="Userspace interface to kernel DRM services"
arch=('x86_64')
url="https://dri.freedesktop.org/"
license=('MIT')
depends=(
    'glibc'
    'libpciaccess'
)
makedepends=(
    'meson'
    'python-docutils'
)
source=(https://dri.freedesktop.org/${pkgname}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(d4bae92797a50f81a93524762e0410a49cd84cfa0f997795bc0172ac8fb1d96a)

build() {
    cd ${pkgname}-${pkgver}

    local meson_args=(
        -D udev=true
        -D valgrind=disabled
        -D etnaviv=disabled
        -D freedreno=disabled
        -D vc4=disabled
        -D install-test-programs=true
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package() {
    cd ${pkgname}-${pkgver}

    ${meson_install} ${pkgdir}
}
