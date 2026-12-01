# Maintainer: miaoermua <miaoermua@gmail.com>
pkgname=oopz-electron
pkgver=2.0.1
pkgrel=1
pkgdesc="Oopz Electron App - Oopz is a free online voice platform. (Uses system-wide Electron runtime from the Arch official repository)"
arch=('x86_64')
url="https://web.oopz.cn/"
license=('MIT')
depends=('electron44')
optdepends=(
    'electron: Fallback generic Electron runtime (official meta package)'
)
makedepends=('git')
provides=($pkgname)
options=(!emptydirs)

source=(
    "main.js"
    "package.json"
    "icon.png"
)
sha256sums=('56a33071bd57f862b9234d651a3e3abf8322dab56ebc88bc27046d9d78b1cb64'
            'd54bb91e855d481db40be34331145c83bcfe0ef213d69e4fa36a76744bfd5434'
            '48572b528586694fb1545607f2be501f26bcf17c599dfbc842b3346f2b6fefac')

package() {
    _datadir="/usr/lib/$pkgname"
    _bindir="/usr/bin"
    _desktopdir="/usr/share/applications"
    _iconsdir="/usr/share/icons/hicolor"

    mkdir -p "$pkgdir$_datadir"
    mkdir -p "$pkgdir$_bindir"
    mkdir -p "$pkgdir$_desktopdir"
    mkdir -p "$pkgdir$_iconsdir/256x256/apps"

    cp "$srcdir/main.js" "$pkgdir$_datadir/"
    cp "$srcdir/package.json" "$pkgdir$_datadir/"
    cp "$srcdir/icon.png" "$pkgdir$_iconsdir/256x256/apps/$pkgname.png"

    cat > "$pkgdir$_bindir/oopz-electron" << 'EOF'
#!/bin/sh
APP_DIR="/usr/lib/oopz-electron"
cd "$APP_DIR" || exit 1

# Runtime resolution order:
# 1. $ELECTRON_PATH  - explicit user override (absolute path to an electron binary)
# 2. electron44      - target runtime (Arch official repository, declared in depends)
# 3. electron        - generic fallback (Arch official meta package, tracks latest stable)
if [ -n "$ELECTRON_PATH" ] && [ -x "$ELECTRON_PATH" ]; then
  ELECTRON_BIN="$ELECTRON_PATH"
elif command -v electron44 >/dev/null 2>&1; then
  ELECTRON_BIN="$(command -v electron44)"
elif command -v electron >/dev/null 2>&1; then
  ELECTRON_BIN="$(command -v electron)"
else
  echo "Error: Electron runtime not found." >&2
  echo "Install the target runtime from the Arch official repository:" >&2
  echo "  sudo pacman -S electron44" >&2
  echo "Or set ELECTRON_PATH to an Electron binary and retry." >&2
  exit 127
fi

echo "[Tip] 首次加载资源可能需要 10s 左右"
exec "$ELECTRON_BIN" main.js "$@"
EOF
    chmod +x "$pkgdir$_bindir/oopz-electron"

    cat > "$pkgdir$_desktopdir/$pkgname.desktop" << EOF
[Desktop Entry]
Name=Oopz
Comment=Oopz Electron App
Exec=$pkgname
Icon=$pkgname
Terminal=false
Type=Application
Categories=Network;Chat;
StartupWMClass=oopz-electron
EOF
    chmod 644 "$pkgdir$_desktopdir/$pkgname.desktop"
}
