pkgname=vescrity-zsh-local
pkgver="0.1.1"
pkgrel=1
pkgdesc='zsh.local, for grml-zsh'
arch=(any)
depends=(
    grml-zsh-config
)
optdepends=(
)
makedepends=()
conflicts=()
source=()
sha256sums=()
prepare() {
  true
}

build() {
  true
}

package() {
  echo ${srcdir}
  install -d "${pkgdir}/etc/zsh/"
  install -Dm644 "${srcdir}/zshrc.local" "${pkgdir}/etc/zsh/zshrc.local"
}
