# Maintainer: Stefano Capitani <stefanoatmanjarodotorg>
# Maintainer: Bernhard Landauer <oberon@manjaro.org>

pkgname=lightdm-settings
pkgver=1.4.2
pkgrel=1
pkgdesc="A configuration tool for the LightDM display manager "
_add_group=add-autologin-group
arch=('any')
url="https://github.com/linuxmint/${pkgname}"
license=('GPL3')
depends=('hicolor-icon-theme'
    'lightdm-slick-greeter'
    'polkit'
    'python-gobject'
    'python-setproctitle'
    'python-xapp')
makedepends=('desktop-file-utils' 'gettext')
install=$_add_group.install
source=("$url/archive/$pkgver.tar.gz"
    "$_add_group.script"
    "$_add_group.service")
sha256sums=('b1dbceb833ee5d7887b66322f0130de94f25e85b4bdfcada32620dae0f404ced'
            '8b665387245531d4d25ffee9636a3735667876937238c376d7eece97f7a82c14'
            '2199300cc27b6b407e46206abd181b2be2679d2520ddd183e4a37a3fc691739a')

build() {
  cd $pkgname-$pkgver
  make
}

package() {
  cd $pkgname-$pkgver
  cp -r usr $pkgdir
  
#install systemd service
  cd /$srcdir
  install -Dm755 $_add_group.script $pkgdir/usr/bin/$_add_group
  install -Dm644 $_add_group.service $pkgdir/etc/systemd/system/$_add_group.service
}
