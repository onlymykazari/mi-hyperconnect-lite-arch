# Maintainer: onlymykazari <onlymykazari@users.noreply.github.com>
pkgname=mi-hyperconnect-lite
pkgver=2.3.1
_upstream_tag=v2.3.1
pkgrel=2
pkgdesc="Xiaomi HyperConnect Lite — native Rust file transfer and clipboard sync for Xiaomi devices"
arch=('aarch64' 'x86_64')
url="https://github.com/Aurum807/mi-hyperconnect-lite"
license=('MIT')
depends=(
  'ca-certificates'
  'dbus'
  'gcc-libs'
  'glibc'
  'gtk3'
  'hicolor-icon-theme'
  'libayatana-appindicator'
  'libglvnd'
  'libx11'
  'libxcb'
  'libxcursor'
  'libxext'
  'libxfixes'
  'libxi'
  'libxkbcommon'
  'libxkbcommon-x11'
  'libxrandr'
  'libxrender'
  'wayland'
)
makedepends=(
  'pkgconf'
  'protobuf'
  'rust'
)
optdepends=(
  'mesa: OpenGL renderer (software rendering also works)'
  'noto-fonts-cjk: Chinese font fallback for the UI'
  'xdg-desktop-portal: native file picker dialogs'
  'xdg-utils: open links with the system default handler'
)
install="$pkgname.install"
source=(
  "$pkgname-$pkgver.tar.gz::$url/archive/refs/tags/$_upstream_tag.tar.gz"
  "fix-linux-gtk-tray.patch"
)
sha256sums=(
  '27ace0d39b05c1babbf253a9eb05018171825b6730acae078ba68ae68148d7a7'
  'b5b7e92257c8ec050b4841a5fc2f0f34312fbbec57a62b9524417d0ca50a6c9f'
)

prepare() {
  cd "$srcdir/$pkgname-$pkgver"
  patch -Np1 -i "$srcdir/fix-linux-gtk-tray.patch"
}

build() {
  cd "$srcdir/$pkgname-$pkgver"
  cargo build --release --locked
}

package() {
  local src="$srcdir/$pkgname-$pkgver"

  install -Dm755 "$src/target/release/mi-hyperconnect" \
    "$pkgdir/usr/bin/mi-hyperconnect"
  install -Dm644 "$src/docs/images/logo.svg" \
    "$pkgdir/usr/share/icons/hicolor/scalable/apps/mi-hyperconnect.svg"
  install -Dm644 "$startdir/mi-hyperconnect.desktop" \
    "$pkgdir/usr/share/applications/mi-hyperconnect.desktop"
  install -Dm644 "$src/LICENSE" \
    "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
  install -Dm644 "$src/THIRD_PARTY_NOTICES.md" \
    "$pkgdir/usr/share/licenses/$pkgname/THIRD_PARTY_NOTICES.md"
  install -Dm644 "$src/README.md" \
    "$pkgdir/usr/share/doc/$pkgname/README.md"
}
