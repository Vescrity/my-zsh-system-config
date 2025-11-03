pkgname=vescrity-zsh-config
pkgver="0.1.4"
pkgrel=1
pkgdesc='zsh config for grml-zsh'
arch=(any)
depends=(
    grml-zsh-config
)
optdepends=()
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
  install -d "${pkgdir}/etc/zsh/"
  install -Dm644 "${srcdir}/zshrc.local" "${pkgdir}/etc/zsh/zshrc.local"
  install -d "${pkgdir}/usr/share/zsh/"
  cp -r "${srcdir}/functions" "${pkgdir}/usr/share/zsh"
}
