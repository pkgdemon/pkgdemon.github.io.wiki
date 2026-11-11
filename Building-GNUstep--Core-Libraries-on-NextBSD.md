# Building GNUstep core libraries on NextBSD

This guide clones the core library sources and builds and installs them by hand on NextBSD, using only NextBSD packages. Nothing comes from FreeBSD ports.

It builds stock upstream sources: the latest commit on each library's default branch, with no pinned commits and none of Gershwin's patches. The build steps and NextBSD flags come from `make corelibs` in [gershwin-developer](https://github.com/pkgdemon/gershwin-developer/tree/dev), plus libs-corebase, which `make corelibs` doesn't build.

libdispatch and the blocks runtime aren't built here. This guide uses the ones already in NextBSD's base system, `libsystem_dispatch` and `libsystem_blocks`, which have Mach enabled. That is an experiment: see [Known problem](#known-problem-main-queue-wakeups) before relying on it. A stock libdispatch build is kept at the end as a backup.

The libraries end up in `/System/Library`:

| Order | Library | What it is |
|--:|---|---|
| 1 | tools-make | gnustep-make, with the `gershwin` filesystem layout |
| 2 | libobjc2 | Objective-C runtime |
| 3 | libs-base | Foundation |
| 4 | libs-corebase | Core Foundation |
| 5 | libs-gui | AppKit |
| 6 | libs-back | X11 drawing backend, using cairo |
| 7 | libs-av | Audio and video, using FFmpeg |

The order matters. Each library needs the ones before it. tools-make comes before libobjc2 because libobjc2's build asks gnustep-make where to install.

Everything below runs as root, in one `sh` session, because each step depends on the environment set earlier.

## 1. Install the NextBSD packages

No X libraries for display server development

```sh
pkg install -y NextBSD-toolchain NextBSD-mesa NextBSD-gnustep-support
```

X libraries

```sh
pkg install -y NextBSD-xlibre NextBSD-xlibs NextBSD-mesa-x11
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
LINKDIR=/Developer/Link
mkdir -p $LINKDIR
ln -sf /usr/lib/system/libsystem_dispatch.so $LINKDIR/libdispatch.so
ln -sf /usr/lib/system/libsystem_blocks.so $LINKDIR/libBlocksRuntime.so
DISPATCH_INCLUDE=/usr/include
BLOCKS_INCLUDE=/usr/include
BLOCKS_LIB=/usr/lib/system/libsystem_blocks.so

export LIBRARY_PATH=/usr/X11/lib:$LINKDIR
export GNUSTEP_INSTALLATION_DOMAIN=SYSTEM

ARCH=$(uname -m)
[ "$ARCH" = amd64 ] && ARCH=x86_64
BUILD_FLAG="--build=${ARCH}-nextbsd-freebsd"
```

Why each one is there:

- **`umask 022`**: GNUstep refuses a group-writable `GNUstep.conf`.
- **`ac_cv_prog_cc_c23=no`**: otherwise configure switches to C23, which GNUstep doesn't compile under.
- **`CPATH`, `LIBRARY_PATH`**: clang doesn't search `/usr/X11` by itself.
- **`LINKDIR`**: NextBSD's libraries are deliberately not named `libdispatch.so` or `libBlocksRuntime.so`, but GNUstep's builds link `-ldispatch`. These symlinks satisfy the linker only. Keep this directory out of every runtime search path, so nothing can load the wrong library by that name.
- **`BUILD_FLAG`**: `config.guess` doesn't recognise NextBSD.

Use `gmake` throughout. On NextBSD, `make` is BSD make.

## 4. Build and install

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
    -DBlocksRuntime_INCLUDE_DIR=$BLOCKS_INCLUDE \
    -DBlocksRuntime_LIBRARIES=$BLOCKS_LIB
gmake -j"$CPUS" && gmake install
```

### libs-base

`-L/usr/lib/system` is what lets configure find NextBSD's `libdns_sd`. Without it, libs-base builds with no Bonjour support and `NSNetServiceBrowser` crashes. `/System/Library/Libraries` comes first so libobjc2 is the one built above.

```sh
cd $SOURCES/libs-base
./configure \
    $BUILD_FLAG \
    --with-dispatch-include=$DISPATCH_INCLUDE \
    --with-dispatch-library=$LINKDIR \
    --with-zeroconf-api=mdns \
    LDFLAGS="-L/System/Library/Libraries -L$LINKDIR -L/usr/lib/system"
gmake -j"$CPUS" && gmake install && gmake clean
```

### libs-corebase

Its configure finds NextBSD's ICU through `icu-i18n` and libdispatch through the flags below. The ICU headers are in `/usr/include/icucore`, and configure doesn't pass that path on to the compile, so `gmake` needs the `icu-i18n` flags too.

```sh
cd $SOURCES/libs-corebase
./configure \
    $BUILD_FLAG \
    CPPFLAGS="-I/System/Library/Headers" \
    LDFLAGS="-L/System/Library/Libraries -L$LINKDIR"
gmake -j"$CPUS" CPPFLAGS="-I/System/Library/Headers $(pkg-config --cflags icu-i18n)" && gmake install && gmake clean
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

### Running GNUstep without a Window Manager

```
defaults write NSGlobalDomain GSBackHandlesWindowDecorations NO
```

### Fonts

GNUstep gets its fonts from fontconfig, which needs at least one scalable font before apps can display properly. `NextBSD-xlibre` only ships bitmap fonts, and fontconfig is set to ignore those. With no usable font, `fc-list` prints nothing and apps start with tiny, blank windows.

Install DejaVu, the first font GNUstep looks for. As root:

```sh
mkdir -p /System/Library/Fonts
fetch -o /tmp/dejavu.tar.bz2 https://github.com/dejavu-fonts/dejavu-fonts/releases/download/version_2_37/dejavu-fonts-ttf-2.37.tar.bz2
tar -xjf /tmp/dejavu.tar.bz2 -C /tmp
cp /tmp/dejavu-fonts-ttf-2.37/ttf/*.ttf /System/Library/Fonts/
rm -rf /tmp/dejavu.tar.bz2 /tmp/dejavu-fonts-ttf-2.37
fc-cache -f /System/Library/Fonts
fc-match monospace
```

`fc-match` should print DejaVu Sans Mono. Restart any GNUstep apps that were already running.

## 5. Check the install

```sh
ls -l /System/Library/Libraries/libobjc.so \
      /System/Library/Libraries/libgnustep-base.so \
      /System/Library/Libraries/libgnustep-corebase.so \
      /System/Library/Libraries/libgnustep-gui.so
ldd /System/Library/Libraries/libgnustep-base.so | grep -E 'dispatch|Blocks|blocks|objc|dns_sd'
readelf -d /System/Library/Libraries/libgnustep-base.so | grep NEEDED | grep -i dispatch
gnustep-config --variable=GNUSTEP_SYSTEM_LIBRARIES
```

`libobjc` should resolve to `/System/Library/Libraries`, and `libsystem_dispatch`, `libsystem_blocks` and `libdns_sd` to `/usr/lib/system`. `readelf` should name `libsystem_dispatch.so`. If it says `libdispatch.so`, the binary would load the wrong library by that name, so stop and fix that first. `gnustep-config` should print `/System/Library/Libraries`. It's on `PATH` once `GNUstep.sh` is sourced.

## 6. Build apps

To build apps such as Terminal, FileViewer, InnerSpace, WindowManager and the Dock as a normal user, see [Building GNUstep apps on NextBSD](Building-GNUstep-Apps-on-NextBSD).

## Known problem: main queue wakeups

From reading the code, blocks sent to the main queue with `dispatch_async` may not wake the run loop on NextBSD with unmodified libs-base. **[Main queue wakeups on NextBSD](Building-GNUstep--Core-Libraries-on-NextBSD---Main-Queue-Wakeups)** explains the theory, has a test program to confirm or rule it out, and describes the proposed fix.

## Rebuilding one library

Set up the environment from step 3, source `GNUstep.sh`, then repeat that library's section. To move to upstream's latest first, run `git -C $SOURCES/<library> pull`. libs-base, libs-corebase, libs-gui and libs-back must be rebuilt in that order if an earlier one changes its ABI.

## What this leaves out

`make corelibs` also installs three non-library pieces, which this guide skips:

- **gershwin-system**: session scripts and system defaults.
- **gershwin-assets**: fonts and pictures.
- **plistupdate**: a build hook from gershwin-components that stamps build details into each app's `Info-gnustep.plist`.

They aren't needed to build the libraries.

This guide also doesn't include Gershwin's patches, which change how some of these libraries behave. For the full desktop with those patches and known-good commits, use `make install` from gershwin-developer instead of this guide.

`libs-steptalk` is in gershwin-developer's `Repositories.csv` but isn't part of `make corelibs`, so it's left out here.

## Backup: stock libdispatch

This builds Apple's upstream libdispatch without Mach into `/System/Library/Libraries`, instead of using NextBSD's. It's useful for comparing behaviour. It has the same [main queue problem](#known-problem-main-queue-wakeups), and since the source isn't NextBSD's, fixing it would mean patching libs-base.

Do this after step 3 and before tools-make. `<mach/mach.h>` exists system-wide on NextBSD, so the `sed` turns off the source's Mach paths.

```sh
git clone https://github.com/apple/swift-corelibs-libdispatch.git $SOURCES/swift-corelibs-libdispatch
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

LINKDIR=/System/Library/Libraries
DISPATCH_INCLUDE=/System/Library/Headers
BLOCKS_INCLUDE=/System/Library/Headers
BLOCKS_LIB=/System/Library/Libraries/libBlocksRuntime.so
export LIBRARY_PATH=/usr/X11/lib:$LINKDIR
```

The rest of the guide then uses these values. `DISPATCH_INCLUDE` makes libs-base compile against the stock libdispatch's headers. Left at `/usr/include`, libs-base would use NextBSD's headers while linking the stock library. In step 5, `libdispatch` should resolve to `/System/Library/Libraries`.
