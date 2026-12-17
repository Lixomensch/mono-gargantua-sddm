# Maintainer: Lixomensch <https://github.com/Lixomensch>

pkgname=sddm-theme-mono-gargantua-git
pkgver=0.0.0
pkgrel=1
pkgdesc="A monochromatic black & white theme for SDDM featuring Gargantua"
arch=('any')
url="https://github.com/Lixomensch/mono-gargantua-sddm"
license=('GPL-3.0-or-later')
depends=('sddm' 'qt6-declarative' 'qt6-svg')
optdepends=('qt6-virtualkeyboard: virtual keyboard support'
            'ttf-jetbrains-mono-nerd: font used by the theme')
provides=('sddm-theme-mono-gargantua')
conflicts=('sddm-theme-mono-gargantua')
source=("$pkgname::git+${url}.git")
sha256sums=('SKIP')

pkgver() {
    cd "$srcdir/$pkgname"
    printf "r%s.%s" "$(git rev-list --count HEAD)" "$(git rev-parse --short HEAD)"
}

package() {
    cd "$srcdir/$pkgname"

    local _themedir="$pkgdir/usr/share/sddm/themes/mono-gargantua-sddm"

    install -d "$_themedir"

    # Install main QML and config files
    install -Dm644 Main.qml "$_themedir/Main.qml"
    install -Dm644 theme.conf "$_themedir/theme.conf"
    install -Dm644 metadata.desktop "$_themedir/metadata.desktop"
    install -Dm644 preview.png "$_themedir/preview.png"

    # Install components
    install -d "$_themedir/Components"
    install -Dm644 Components/*.qml "$_themedir/Components/"

    # Install assets (icons)
    install -d "$_themedir/Assets"
    install -Dm644 Assets/*.svgz "$_themedir/Assets/"

    # Install backgrounds
    install -d "$_themedir/Backgrounds"
    install -Dm644 Backgrounds/*.jpg "$_themedir/Backgrounds/"

    # Install license file
    install -Dm644 COPYING "$_themedir/COPYING"
}
