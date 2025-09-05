pkgname=polkit
pkgver=126
pkgrel=1
pkgdesc="Application development toolkit for controlling system-wide privileges"
arch=('x86_64')
url="https://gitlab.freedesktop.org/polkit/polkit"
license=('LGPL-2.0-or-later')
depends=(
    'duktape'
    'expat'
    'glib2'
    'glibc'
    'linux-pam'
    'systemd-libs'
)
makedepends=(
    'dbus'
    'docbook-xml'
    'docbook-xsl'
    'glib2-devel'
    'gobject-introspection'
    'meson'
    'systemd'
)
backup=(etc/pam.d/polkit-1)
install=${pkgname}.install
source=(https://github.com/polkit-org/polkit/archive/${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(2814a7281989f6baa9e57bd33bbc5e148827e2721ccef22aaf28ab2b376068e8)

build() {
    cd ${pkgname}-${pkgver}

    local meson_args=(
        -Dman=true
        -Dsession_tracking=logind
        -Dtests=true
        -Dpolkitd_uid=27
        -Dos_type=lfs
        -Dpolkitd_user=polkitd
        -Dpam_prefix=/etc/pam.d
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package() {
    cd ${pkgname}-${pkgver}

    ${meson_install} ${pkgdir}
}
