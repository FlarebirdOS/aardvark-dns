pkgname=aardvark-dns
pkgver=1.16.0
pkgrel=1
pkgdesc="Authoritative dns server for A/AAAA container records"
arch=('x86_64')
url="https://github.com/containers/aardvark-dns"
license=('Apache-2.0')
depends=(
    'gcc-libs'
    'glibc'
)
makedepends=(
    'rust'
)
source=(https://github.com/containers/aardvark-dns/archive/v${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(6c84a3371087d6af95407b0d3de26cdc1e720ae8cd983a9bdaec8883e2216959)

prepare() {
    cd ${pkgname}-${pkgver}

    cargo fetch --locked --target "$(rustc -vV | sed -n 's/host: //p')"
}

build() {
    cd ${pkgname}-${pkgver}

    cargo build --frozen --release --all-features
}

package() {
    cd ${pkgname}-${pkgver}

    install -vDm 755 target/release/${pkgname} -t ${pkgdir}/usr/libexec/podman/
}

