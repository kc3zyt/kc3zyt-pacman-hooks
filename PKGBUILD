pkgname=kc3zyt-pacman-hooks
pkgver=20260405
pkgrel=3
pkgdesc="My pacman hooks"
arch=('i686' 'x86_64' 'armv7h' 'aarch64')
license=('MIT')
provides=("$pkgname")
depends=(zfs-prune-snapshots)
source=(01-zfs-snap-pac.hook
	02-zfs-prune-pac.hook
	zfs-snap-pac)

sha256sums=('f5b596fed8bfdb3253ee3465c4a2b5765564a8f9811986ec9875779d3aae2fae'
            '8f0e39eb01f191477bc2e51a05a5737a8cb592ffd663f3f47192d8281dedbb11'
            'f330846f68da1a52db330bf0bf270eb3e2055acd98afd13cbc0e08c173b49c1d')

package() {
	install -D -m644 "01-zfs-snap-pac.hook" "$pkgdir/usr/share/libalpm/hooks/01-zfs-snap-pac.hook"
	install -D -m644 "02-zfs-prune-pac.hook" "$pkgdir/usr/share/libalpm/hooks/02-zfs-prune-pac.hook"
	install -D -m755 "zfs-snap-pac" "$pkgdir/usr/share/libalpm/scripts/zfs-snap-pac"
}
