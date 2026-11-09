# Building GNUstep core libraries on NextBSD

This guide clones the core library sources and builds and installs them by hand on NextBSD, using only NextBSD packages. Nothing comes from FreeBSD ports.

It builds stock upstream sources: the latest commit on each library's default branch, with no pinned commits and none of Gershwin's patches. The build steps and NextBSD flags come from `make corelibs` in [gershwin-developer](https://github.com/pkgdemon/gershwin-developer/tree/dev), plus libs-corebase, which `make corelibs` doesn't build. The libraries end up in `/System/Library`:

| Order | Library | What it is |
|--:|---|---|
| 1 | swift-corelibs-libdispatch | Grand Central Dispatch and the blocks runtime, built without Mach |
| 2 | tools-make | gnustep-make, with the `gershwin` filesystem layout |
| 3 | libobjc2 | Objective-C runtime |
| 4 | libs-base | Foundation |
| 5 | libs-corebase | Core Foundation |
| 6 | libs-gui | AppKit |
| 7 | libs-back | X11 drawing backend, using cairo |
| 8 | libs-av | Audio and video, using FFmpeg |

The order matters. Each library needs the ones before it. tools-make comes before libobjc2 because libobjc2's build asks gnustep-make where to install.

Everything below runs as root, in one `sh` session, because each step depends on the environment set earlier.

## 1. Install the NextBSD packages

```sh
pkg install -y -r NextBSD \
    NextBSD-toolchain \
    NextBSD-xlibs \
    NextBSD-mesa \
    NextBSD-mesa-x11 \
    NextBSD-gnustep-support \
    NextBSD-printing-support
```

`-r NextBSD` keeps `pkg` to the NextBSD repository, even if another repository has been added.

| Package | Provides |
|---|---|
| `NextBSD-toolchain` | clang and lld 19.1.7, gmake, pkgconf, git, CMake, autoconf, automake, libtool |
| `NextBSD-xlibs` | X client libraries in `/usr/X11` |
| `NextBSD-mesa`, `NextBSD-mesa-x11` | EGL, OpenGL, GLX |
| `NextBSD-gnustep-support` | jpeg-turbo, libpng, libtiff, giflib, GnuTLS, cairo, libsndfile, libao, SQLite, flite, FFmpeg |
| `NextBSD-printing-support` | Apple's CUPS, used by libs-gui for printing |

The base system already has the rest: OpenSSL, zlib, ICU, libxml2, libxslt, libffi, curl and `dns_sd`.

## 2. Clone the sources

```sh
mkdir -p /Developer/Sources
cd /Developer/Sources

git clone https://github.com/apple/swift-corelibs-libdispatch.git
git clone https://github.com/gnustep/tools-make.git
git clone https://github.com/gnustep/libobjc2.git
git clone https://github.com/gnustep/libs-base.git
git clone https://github.com/gnustep/libs-corebase.git
git clone https://github.com/gnustep/libs-gui.git
git clone https://github.com/gnustep/libs-back.git
git clone https://github.com/gnustep/libs-av.git
```

These follow each project's default branch, so what you build changes as upstream does.

## 3. Set up the build environment

```sh
umask 022

SOURCES=/Developer/Sources
CPUS=$(sysctl -n hw.ncpu)

export CC=clang CXX=clang++ OBJC=clang
export ac_cv_prog_cc_c23=no
export CPATH=/usr/X11/include
export LIBRARY_PATH=/usr/X11/lib
export GNUSTEP_INSTALLATION_DOMAIN=SYSTEM

ARCH=$(uname -m)
[ "$ARCH" = amd64 ] && ARCH=x86_64
BUILD_FLAG="--build=${ARCH}-nextbsd-freebsd"
```

Why each one is there:

- **`umask 022`**: GNUstep refuses a group-writable `GNUstep.conf`.
- **`ac_cv_prog_cc_c23=no`**: otherwise configure switches to C23, which GNUstep doesn't compile under.
- **`CPATH`, `LIBRARY_PATH`**: clang doesn't search `/usr/X11` by itself.
- **`BUILD_FLAG`**: `config.guess` doesn't recognise NextBSD.

Use `gmake` throughout. On NextBSD, `make` is BSD make.

## 4. Build and install

### libdispatch

NextBSD's own libdispatch in `/usr/lib/system` is built with Mach and is for the system daemons. Gershwin needs the non-Mach build in `/System/Library/Libraries`, which its binaries find first. `<mach/mach.h>` exists system-wide on NextBSD, so the source has to be told not to use it. The `sed` below does that, and it is the only change made to any upstream source in this guide.

```sh
cd $SOURCES/swift-corelibs-libdispatch

grep -rl "__has_include(<mach/mach.h>)" . | grep -vE "/\.git/|/Build/" | \
    xargs -r sed -i.nbsdbak "s#__has_include(<mach/mach.h>)#0#g"

rm -rf Build && mkdir Build && cd Build
cmake .. \
    -DCMAKE_SYSTEM_NAME=FreeBSD \
    -DCMAKE_INSTALL_PREFIX=/System/Library \
    -DCMAKE_INSTALL_LIBDIR=Libraries \
    -DINSTALL_DISPATCH_HEADERS_DIR=/System/Library/Headers/dispatch \
    -DINSTALL_BLOCK_HEADERS_DIR=/System/Library/Headers \
    -DINSTALL_OS_HEADERS_DIR=/System/Library/Headers/os \
    -DINSTALL_PRIVATE_HEADERS=ON \
    -DCMAKE_INSTALL_MANDIR=Documentation/man \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_C_COMPILER=clang \
    -DCMAKE_CXX_COMPILER=clang++ \
    -DHAVE_MACH=OFF
gmake -j"$CPUS" && gmake install
```

`-DCMAKE_SYSTEM_NAME=FreeBSD` makes CMake give `libBlocksRuntime.so` a soname. Without it, libdispatch can't load it.

### tools-make

`libobjc_LIBS=" "` and `--with-objc-lib-flag=" "` keep `-lobjc` out of configure's link tests, since libobjc2 isn't built yet.

```sh
cd $SOURCES/tools-make
./configure \
    $BUILD_FLAG \
    --with-config-file=/System/Library/Preferences/GNUstep.conf \
    --with-layout=gershwin \
    --with-library-combo=ng-gnu-gnu \
    --with-objc-lib-flag=" " \
    LDFLAGS="-L/System/Library/Libraries" \
    CPPFLAGS="-I/System/Library/Headers" \
    libobjc_LIBS=" "
gmake && gmake install

. /System/Library/Makefiles/GNUstep.sh
export GNUSTEP_INSTALLATION_DOMAIN=SYSTEM
```

Everything from here on needs `GNUstep.sh` in the environment. If you come back in a new shell, redo step 3 and source it again.

### libobjc2

```sh
cd $SOURCES/libobjc2
rm -rf Build && mkdir Build && cd Build
cmake .. \
    -DGNUSTEP_INSTALL_TYPE=SYSTEM \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_C_COMPILER=clang \
    -DCMAKE_CXX_COMPILER=clang++ \
    -DEMBEDDED_BLOCKS_RUNTIME=OFF \
    -DBlocksRuntime_INCLUDE_DIR=/System/Library/Headers \
    -DBlocksRuntime_LIBRARIES=/System/Library/Libraries/libBlocksRuntime.so
gmake -j"$CPUS" && gmake install
```

### libs-base

`-L/usr/lib/system` is what lets configure find NextBSD's `libdns_sd`. Without it, libs-base builds with no Bonjour support and `NSNetServiceBrowser` crashes. `/System/Library/Libraries` stays first so libdispatch and libobjc2 still come from the Gershwin builds.

```sh
cd $SOURCES/libs-base
./configure \
    $BUILD_FLAG \
    --with-dispatch-include=/usr/include \
    --with-dispatch-library=/System/Library/Libraries \
    --with-zeroconf-api=mdns \
    LDFLAGS="-L/System/Library/Libraries -L/usr/lib/system"
gmake -j"$CPUS" && gmake install && gmake clean
```

### libs-corebase

Its configure finds NextBSD's ICU through `icu-i18n` and libdispatch through the flags below.

```sh
cd $SOURCES/libs-corebase
./configure \
    $BUILD_FLAG \
    CPPFLAGS="-I/System/Library/Headers" \
    LDFLAGS="-L/System/Library/Libraries"
gmake -j"$CPUS" && gmake install && gmake clean
```

### libs-gui

NextBSD's ICU is Apple's `libicucore`. Passing the `icu-i18n` flags to configure lets it find the headers. Otherwise it falls back to libraries NextBSD doesn't have.

```sh
cd $SOURCES/libs-gui
./configure $BUILD_FLAG CPPFLAGS="$(pkg-config --cflags icu-i18n)"
gmake -j"$CPUS" && gmake install && gmake clean
```

### libs-back

```sh
cd $SOURCES/libs-back
export fonts=no
./configure $BUILD_FLAG
gmake -j"$CPUS" && gmake install && gmake clean
```

### libs-av

```sh
cd $SOURCES/libs-av
gmake -j"$CPUS" && gmake install && gmake clean
```

## 5. Check the install

```sh
ls -l /System/Library/Libraries/libdispatch.so \
      /System/Library/Libraries/libBlocksRuntime.so \
      /System/Library/Libraries/libobjc.so \
      /System/Library/Libraries/libgnustep-base.so \
      /System/Library/Libraries/libgnustep-corebase.so \
      /System/Library/Libraries/libgnustep-gui.so
ldd /System/Library/Libraries/libgnustep-base.so | grep -E 'dispatch|objc|dns_sd'
gnustep-config --variable=GNUSTEP_SYSTEM_LIBRARIES
```

`libdispatch` and `libobjc` should resolve to `/System/Library/Libraries`, and `libdns_sd` to `/usr/lib/system`. `gnustep-config` should print `/System/Library/Libraries`. It's on `PATH` once `GNUstep.sh` is sourced.

## Rebuilding one library

Set up the environment from step 3, source `GNUstep.sh`, then repeat that library's section. To move to upstream's latest first, run `git -C $SOURCES/<library> pull`. libdispatch's `sed` leaves the tree modified, so run `git -C $SOURCES/swift-corelibs-libdispatch checkout .` before pulling it, then apply the `sed` again. libs-base, libs-corebase, libs-gui and libs-back must be rebuilt in that order if an earlier one changes its ABI.

## What this leaves out

`make corelibs` also installs three non-library pieces, which this guide skips:

- **gershwin-system**: session scripts and system defaults.
- **gershwin-assets**: fonts and pictures.
- **plistupdate**: a build hook from gershwin-components that stamps build details into each app's `Info-gnustep.plist`.

They aren't needed to build the libraries.

This guide also doesn't include Gershwin's patches, which change how some of these libraries behave. For the full desktop with those patches and known-good commits, use `make install` from gershwin-developer instead of this guide.

`libs-steptalk` is in gershwin-developer's `Repositories.csv` but isn't part of `make corelibs`, so it's left out here.
