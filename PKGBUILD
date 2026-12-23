# Maintainer: onlymykazari <onlymykazari@users.noreply.github.com>
pkgname=mi-hyperconnect-lite
pkgver=2.3.2
_upstream_tag=v2.3.2
pkgrel=1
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
  "fix-linux-ui-compat.patch"
)
sha256sums=(
  'b0fe7bf47e796b20dd78d026d2b5692f871f1b6050d5342e07157cf152c7e2e2'
  'b5b7e92257c8ec050b4841a5fc2f0f34312fbbec57a62b9524417d0ca50a6c9f'
  '186ee050427c5f6baaab126c48e23ec431979784dac0053dc9d01e6b7ab29c75'
)

prepare() {
  cd "$srcdir/$pkgname-$pkgver"
  patch -Np1 -i "$srcdir/fix-linux-gtk-tray.patch"
  patch -Np1 -i "$srcdir/fix-linux-ui-compat.patch"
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
