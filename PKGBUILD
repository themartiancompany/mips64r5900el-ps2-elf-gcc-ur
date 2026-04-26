# SPDX-License-Identifier: AGPL-3.0

#    -----------------------------------------------------
#    Copyright © 2023, 2024, 2025, 2026
#                Pellegrino Prevete
#
#    All rights reserved
#    -----------------------------------------------------
#
#    This program is free software: you can redistribute
#    it and/or modify it under the terms of the
#    GNU Affero General Public License as published by
#    the Free Software Foundation, either version 3 of
#    the License, or (at your option) any later version.
#
#    This program is distributed in the hope that it
#    will be useful, but WITHOUT ANY WARRANTY;
#    without even the implied warranty of
#    MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
#    See the GNU Affero General Public License for
#    more details.
#
#    You should have received a copy of the
#    GNU Affero General Public License
#    along with this program.
#    If not, see <https://www.gnu.org/licenses/>.

# Maintainers:
#   Truocolo
#     <truocolo@aol.com>
#     <truocolo@0x6E5163fC4BFc1511Dbe06bB605cc14a3e462332b>
#   Pellegrino Prevete (dvorak)
#     <pellegrinoprevete@gmail.com>
#     <dvorak@0x87003Bd6C074C713783df04f36517451fF34CBEf>

# shellcheck disable=SC2034
_os="$(
  uname \
    -o)"
if [[ "${_os}" == "Android" ]]; then
  _libc="ndk-sysroot"
  _compiler="clang"
  _libcompiler="llvm-libs"
elif [[ "${_os}" == "GNU/Linux" ]]; then
  _libc="glibc"
  _compiler="gcc"
  _libcompiler="libgcc"
elif [[ "${_os}" == "Msys" ]]; then
  _libc="msys2-w32api-runtime"
  _libc_headers="msys2-w32api-headers"
  _compiler="gcc"
  _libcompiler="gcc-libs"
  _sh="sh"
else
  _msg=(
    "Unknown os '${_os}'."
  )
  msg \
    "${_msg[*]}"
  _libc="msys2-w32api-runtime"
  _libc_headers="msys2-w32api-headers"
  _compiler="gcc"
  _libcompiler="gcc-libs"
  _sh="sh"
fi
_evmfs_available="$(
  command \
    -v \
    "evmfs" || \
    true)"
if [[ ! -v "_evmfs" ]]; then
  if [[ "${_evmfs_available}" != "" ]]; then
    _evmfs="true"
  elif [[ "${_evmfs_available}" == "" ]]; then
    _evmfs="false"
  fi
fi
_module="ee"
_platform=ps2
target=mips64r5900el-${_platform}-elf
_base="toolchain"
_component=gcc
pkgname="${target}-${_component}"
# pkgver="v10.2.0"
pkgver="11.3.0"
_commit="331453616ac96717cfef82d21c03573c8984f17d"
_pkgver="v${pkgver}"
_islver="0.21"
pkgrel=1
_pkgdesc=(
  "The GNU Compiler Collection (${target}).")
pkgdesc="${_pkgdesc[*]}"
arch=(
  'aarch64'
  'armv7l'
  'armv8l'
  'i686'
  'mips'
  'pentium4'
  'powerpc'
  'x86_64'
)
license=(
  'BSD'
)
_github="https://github.com/ps2dev"
_local="ssh://git@127.0.0.1:/home/git"
url="${_github}/gcc"
depends=(
  "${target}-binutils"
)
makedepends=(
  "${pkgname}-stage1"
  "${target}-newlib"
  # "${target}-newlib-nano"
  "${target}-pthread-embedded"
  "libgmp-static"
  "mpfr-static"
  "libmpc-static"
  "zstd-static"
)
provides=(
  "${pkgname}-stage1"
)
conflicts=(
  "${pkgname}-stage1"
)
optdepends=()
_branch="${_module}-${_pkgver}"
source=(
  "${pkgname}::git+${url}#commit=${_commit}"
  "https://libisl.sourceforge.io/isl-${_islver}.tar.xz"
)
# source=(
#   "${pkgname}::git+${_local}/${_platform}-gcc#commit=${_branch}"
# )
sha256sums=(
  'SKIP'
  '777058852a3db9500954361e294881214f6ecd4b594c00da5eee974cd6a54960'
)

if [[ "${_os}" == "GNU/Linux" ]]; then
  _n_cpu="$(
    getconf \
      _NPROCESSORS_ONLN)"
  _make_opts=(
    -j
      "${_n_cpu}"
  )
fi

cflags=(
  -static
  -O2
  # -Bstatic
  -Wno-implicit-function-declaration
)

ldflags=()
if [[ -v "LDFLAGS" ]]; then
  ldflags+=(
    ${LDFLAGS}
  )
fi
ldflags+=(
  # -Bstatic
  # -Bdynamic
  -s
)

prepare() {
  cd \
    "${srcdir}/${pkgname}" || \
  exit
  rm \
    "isl" || \
  true
  # ln \
  #   -s \
  #   "../isl-${_islver}" \
  #   "isl"
}

# shellcheck disable=SC2154
build() {
  local \
    _build_opts=() \
    _configure_opts=() \
    _cflags=() \
    _ldflags=() \
    _target
  CFLAGS=""
  CXXFLAGS=""
  CPPFLAGS=""
  LDFLAGS=""
  export \
    CFLAGS \
    CXXFLAGS \
    CPPFLAGS \
    LDFLAGS
  # export \
  #   PATH="${PATH}:/usr/${target}/bin"
  _cflags+=(
    ${cflags[@]}
    # -I/usr/include
    # -I/usr/include/isl
    # -L"/usr/lib"
    # -I"/usr/${target}/include"
    # -L"/usr/${target}/lib"
    # -I"/usr/${target}/include/pthread-embedded"
    # -L"/usr/${target}/lib/pthread-embedded"
    # -include "/usr/${target}/include/pthread-embedded/pthread.h"
    # -I"/usr/${target}/include/pthread-embedded/bits"
    # -I"/usr/${target}/include/newlib-nano"
    # -L"/usr/${target}/lib/newlib-nano"
    # -std=c99
    # -std=c++11
    # -nostdinc
  )
  _ldflags+=(
    ${ldflags[@]}
    # -L"/usr/${target}/lib"
    # -L"/usr/${target}/lib/pthread-embedded"
    # -lstdin
    # -l:libisl.a)
    # -ldl
    # -lpthread)
    # -llibisl)
    # -L"/usr/${target}/lib/newlib-nano"
  )
  _build_opts+=(
    ${_make_opts[@]}
    CFLAGS="${_cflags[*]}"
    CPPFLAGS="${_cflags[*]}"
    # CXXFLAGS="${_cflags[*]}"
    LDFLAGS="${_ldflags[*]}"
  )
  cd \
    "${srcdir}/${pkgname}"
  for _target in "${target}"; do
    rm \
      -rf \
      "build-${_target}"
    mkdir \
      -p \
      "build-${_target}"
    cd \
      "build-${_target}"
    _configure_opts=(
      --prefix="/usr"
      --program-prefix="${_target}-"
      --with-local-prefix="/usr/${_target}"
      --with-sysroot="/usr/${_target}"
      --with-build-sysroot="/usr/${_target}"
      --target="${_target}"
      --host="${CHOST}"
      --build="${CHOST}"
      --datarootdir="/usr/${_target}/share"
      --enable-languages="c,c++"
      --disable-bootstrap
      --disable-shared
      --enable-static
      --with-float="hard"
      --with-sysroot="/usr/${_target}"
      --with-newlib
      # --disable-graphite
      # --with-isl
      # --with-osl
      --disable-libssp
      --disable-multilib
      --enable-cxx-flags=-G0
      --enable-threads="posix"
      FLAGS=-fPIC
      CPPFLAGS=-fPIC
      --disable-tls
  )
  export \
    CFLAGS="${_cflags[*]}" \
    CXXFLAGS="${_cflags[*]}" \
    CPPFLAGS="${_cflags[*]}" \
    LDFLAGS="${_ldflags[*]}"
    # CC="/usr/bin/${target}-gcc" \
    # CPP="/usr/bin/${target}-cpp" \
    # CXX="/usr/bin/${target}-g++" \
    # CC="/usr/bin/gcc-11" \
    # CPP="/usr/bin/cpp-11" \
    # CXX="/usr/bin/g++-11" \
    # CC="/usr/bin/gcc-7" \
    # CPP="/usr/bin/cpp-7" \
    # CXX="/usr/bin/g++-7" \
    "../configure" \
      "${_configure_opts[@]}"
    # CC="/usr/bin/${target}-gcc" \
    # CPP="/usr/bin/${target}-cpp" \
    # CXX="/usr/bin/${target}-g++" \
    # CC="/usr/bin/gcc-11" \
    # CPP="/usr/bin/cpp-11" \
    # CXX="/usr/bin/g++-11" \
    make \
      "${_build_opts[@]}" \
      all
    cd \
      ".."
  done
}

# shellcheck disable=SC2154
package() {
  local \
    _target
  cd \
    "${srcdir}/${pkgname}"
  for _target in "${target}"; do
    cd \
      "build-${_target}"
    make \
      DESTDIR="${pkgdir}" \
      "${_make_opts[@]}" \
      install-strip
    cd \
      ".."
  done
}
