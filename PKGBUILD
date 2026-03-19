# Maintainer: BanHammer


## options
: ${_ffmpeg:=ffmpeg} # for alternate ffmpeg package

_pkgname="artemis-qt"
pkgname="$_pkgname-git"
pkgver=0.6.7.dev.20250831.0017.afe2de7
pkgrel=1
pkgdesc='GameStream client for PCs'
url="https://github.com/wjbeckett/artemis"
license=('GPL-3.0-or-later')
arch=('aarch64' 'x86_64')

depends=(
  "$_ffmpeg"
  'qt6-base'
  'qt6-declarative'
  'qt6-svg'
  'sdl2_ttf'
)
makedepends=(
  'git'
  'vulkan-headers'
)
optdepends=(
  'libva-intel-driver: hardware acceleration for Intel GPUs GMA 4500 (2008) up to Coffee Lake (2017)'
  'intel-media-driver: hardware acceleration for Intel GPUs starting from Broadwell (2014) and newer (e.g. Intel Arc)'
)

provides=("$_pkgname")
conflicts=("$_pkgname")

_pkgsrc="$_pkgname"
source=("$_pkgsrc"::"git+$url.git")
sha256sums=('SKIP')

prepare() {
  cd "$_pkgsrc"
  git rm -r libs # don't use prebuilt binaries
  git submodule update --init --recursive --depth=1
}

build() {
  [ "$_ffmpeg" != "ffmpeg" ] && export PKG_CONFIG_PATH="/usr/lib/$_ffmpeg/pkgconfig/"

  cd "$_pkgsrc"
  sed -i 's/^Exec=artemis/Exec=env FORCE_VAAPI=1 artemis/' ./app/deploy/linux/com.artemis_desktop.Artemis.desktop
  qmake6 'artemis.pro' PREFIX='/usr'
  make
}

package() {
  make -C "$_pkgsrc" INSTALL_ROOT="$pkgdir" install
}
