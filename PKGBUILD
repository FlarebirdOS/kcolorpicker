pkgname=kcolorpicker
pkgver=0.3.1
pkgrel=1
pkgdesc="Qt based Color Picker with popup menu"
arch=('x86_64')
url="https://github.com/DamirPorobic/kColorPicker"
license=('LGPL-3.0-only')
depends=(
    'gcc-libs'
    'glibc'
    'qt6-qtbase'
)
makedepends=(
    'cmake'
    'git'
)
source=(git+ssh://git@github.com/ksnip/kColorPicker#tag=v${pkgver})
sha256sums=(30e6914d81a79648d8430e30498a7952f4f93b50cd5078ad5d9724ab8ae569eb)

build() {
    cd kColorPicker

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D BUILD_SHARED_LIBS=ON
        -D BUILD_WITH_QT6=ON
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd kColorPicker

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
