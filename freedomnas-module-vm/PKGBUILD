# Maintainer: FreedomNAS Team <dev@freedomnas.io>
pkgbase=freedomnas-module-vm
pkgname=(freedomnas-module-vm)
_repo=freedomnas-vm
_basever=0.1.0
_ref=${FREEDOMNAS_REF:-dev}
pkgver=0.1.0
pkgrel=1
pkgdesc="Virtual machines for FreedomNAS: QEMU with KVM"
arch=('any')
url="https://github.com/FreedomNAS/freedomnas-vm"
license=('MPL-2.0')
depends=('freedomnas-core>0.9.12' 'freedomnas-webui>0.9.12' 'qemu-base' 'edk2-ovmf' 'python')
makedepends=(git)
case "${_ref}" in
    v[0-9]*) _fragment="tag=${_ref}" ;;
    *) _fragment="branch=${_ref}" ;;
esac
source=("git+https://github.com/FreedomNAS/${_repo}.git#${_fragment}")
sha256sums=('SKIP')

pkgver() {
    cd "${srcdir}/${_repo}"
    case "${_ref}" in
        main|v[0-9]*) printf '%s' "${_basever}" ;;
        *) printf '%s+%s.%s' "${_basever}" \
               "$(git log -1 --format=%cd --date=format:%Y%m%d%H%M%S)" \
               "$(git log -1 --format=%h)" ;;
    esac
}

_install() {
    cd "${srcdir}/${_repo}"

    mkdir -p "${pkgdir}/usr/lib/freedomnas/modules"
    mkdir -p "${pkgdir}/usr/lib/freedomnas/profiles"
    cp -r modules/vm  "${pkgdir}/usr/lib/freedomnas/modules/vm"
    cp -r profiles/vm "${pkgdir}/usr/lib/freedomnas/profiles/vm"

    if [ -f LICENSE ]; then install -Dm 644 LICENSE "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"; fi
    if [ -f README.md ]; then install -Dm 644 README.md "${pkgdir}/usr/share/doc/${pkgname}/README.md"; fi
}

package_freedomnas-module-vm() {
    _install
}
