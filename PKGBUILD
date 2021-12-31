# Maintainer: Bernhard Landauer <bernhard[at]manjaro[dot]org>
# Contributor: Helmut Stult

pkgname=lightdm-settings
pkgver=1.5.7
pkgrel=1
pkgdesc="A configuration tool for the LightDM display manager "
_add_group=add-autologin-group
arch=('any')
url="https://github.com/linuxmint/lightdm-settings"
license=('GPL3')
depends=('hicolor-icon-theme'
         'lightdm-slick-greeter'
         'polkit'
         'python-gobject'
         'python-setproctitle'
         'python-xapp')
makedepends=('desktop-file-utils' 'gettext')
install="$_add_group.install"
source=("$pkgname-$pkgver.tar.gz::$url/archive/$pkgver.tar.gz"
        "$_add_group.script"
        "$_add_group.service")
sha256sums=('71dd46276e3a5101940e4e91d85681e4b4516966aa7195f79f8eb191c898ea2b'
            '8b665387245531d4d25ffee9636a3735667876937238c376d7eece97f7a82c14'
            '2199300cc27b6b407e46206abd181b2be2679d2520ddd183e4a37a3fc691739a')

build() {
  cd "$pkgname-$pkgver"
  make
}

package() {
  cd "$pkgname-$pkgver"
  cp -r usr "$pkgdir"

  #install systemd service
  install -Dm755 "$srcdir/$_add_group.script" "$pkgdir/usr/bin/$_add_group"
  install -Dm644 "$srcdir/$_add_group.service" "$pkgdir/etc/systemd/system/$_add_group.service"
}
