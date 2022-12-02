# Maintainer: Bernhard Landauer <bernhard[at]manjaro[dot]org>
# Maintainer: Mark Wagie <mark at manjaro dot org>
# Contributor: Helmut Stult

pkgname=lightdm-settings
pkgver=1.6.0
pkgrel=1
pkgdesc="A configuration tool for the LightDM display manager "
arch=('any')
url="https://github.com/linuxmint/lightdm-settings"
license=('GPL3')
depends=('hicolor-icon-theme'
         'lightdm-slick-greeter'
         'lsb-release'
         'polkit'
         'python-gobject'
         'python-setproctitle'
         'python-xapp')
install='add-autologin-group.install'
source=("$pkgname-$pkgver.tar.gz::$url/archive/$pkgver.tar.gz"
        'add-autologin-group.script'
        'add-autologin-group.service')
sha256sums=('0812aa3e5e254c0ac86052ba026d5a2e6c0e5aec1e1ce74a7a32ec44ede04335'
            '1f9fd7253f69b2c59f7ca247edfd6b3a566ce7e3291f131fc021a8ca10bb2eb5'
            '2199300cc27b6b407e46206abd181b2be2679d2520ddd183e4a37a3fc691739a')

build() {
  cd "$pkgname-$pkgver"
  make
}

package() {
  cd "$pkgname-$pkgver"
  cp -r usr "$pkgdir"

  # install systemd service
  install -Dm755 "$srcdir/add-autologin-group.script" "$pkgdir/usr/bin/add-autologin-group"
  install -Dm644 "$srcdir/add-autologin-group.service" -t "$pkgdir/usr/lib/systemd/system/"
}
