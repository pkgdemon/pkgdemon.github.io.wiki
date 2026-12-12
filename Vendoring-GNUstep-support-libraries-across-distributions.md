# Building every GNUstep dependency into /System

**Status: a plan to explore. Nothing here is built yet.**

The idea: on NextBSD, FreeBSD, Arch, Debian and Devuan, install only a handful of packages from the OS. Then one repo with a top-level `GNUmakefile` builds **every library GNUstep needs** from source, with plain `gmake` and `gmake install`, into `/System`. After that, the GNUstep core libraries build against them.

This page covers **GNUstep only**: what tools-make, libobjc2, libdispatch, libs-base, libs-corebase, libs-gui, libs-back and libs-av need. What Gershwin needs on top of that (squashfs, SANE, poppler, …) is a second repo with its own plan: [Building Gershwin's dependencies into /System on top of GNUstep](Building-Gershwin-dependencies-into-System-on-top-of-GNUstep).

## The starting point on every OS

| From the OS | Why it stays with the OS |
|---|---|
| **clang** | The compiler. It brings the C library and its headers, and the C++ runtime (libc++ on NextBSD and FreeBSD, libstdc++ on Linux). |
| **gmake** | Runs the top-level `GNUmakefile` and GNUstep's own makefiles. |
| **cmake** | Builds libobjc2, libdispatch, ninja and the dependencies that use CMake. |
| **git** | The only way sources are fetched (see [Sources](#sources-git-only)). |
| **XLibre** | The X server and the X client libraries with their headers: libX11, libxcb, libXext, libXrender, libXfixes, libXcursor, libXrandr, libXt, libXmu. On Debian, Devuan and Arch that means the client libraries' development files too. On NextBSD it's NextBSD-xlibre and NextBSD-xlibs in `/usr/X11`. |

Everything else GNUstep needs is built by the repo. That includes the **build tools** that aren't in that list: `m4`, `pkgconf`, `ninja`, `meson`, the Python that meson runs on, and `nasm`.

Also assumed from the OS: a POSIX `sh`, `sed`, `awk`, `grep`, `tar` and `gzip`, and `sha256sum` or `sha256`. All five systems have these in a base install.

## Where everything goes in /System

Gershwin's tools-make layout (`--with-layout=gershwin`) already defines the directories, and Gershwin's binaries already carry a RUNPATH to `/System/Library/Libraries`. The dependencies install into the same places:

| What | Directory | autotools | CMake (prefix `/System/Library`) | meson (prefix `/System/Library`) |
|---|---|---|---|---|
| Shared libraries, `.pc` files | `/System/Library/Libraries` (`.pc` in `Libraries/pkgconfig`) | `--libdir` | `CMAKE_INSTALL_LIBDIR=Libraries` | `--libdir=Libraries` |
| Headers | `/System/Library/Headers` | `--includedir` | `CMAKE_INSTALL_INCLUDEDIR=Headers` | `--includedir=Headers` |
| Programs (`ffmpeg`, `curl`, …) | `/System/Library/Tools` | `--bindir`, `--sbindir` | `CMAKE_INSTALL_BINDIR=Tools` | `--bindir=Tools` |
| Man pages | `/System/Library/Documentation/man` | `--mandir` | `CMAKE_INSTALL_MANDIR=…` | `--mandir=…` |
| Data files (ICU data, fontconfig's DTD, …) | `/System/Library/Resources` *(proposed)* | `--datarootdir` | `CMAKE_INSTALL_DATAROOTDIR=Resources` | `--datadir=Resources` |
| Configuration (`fonts.conf`, …) | `/System/Library/Preferences` *(proposed)* | `--sysconfdir` | `CMAKE_INSTALL_SYSCONFDIR=Preferences` | `--sysconfdir=Preferences` |
| Build-only tools (m4, pkgconf, ninja, Python, meson, nasm) | `/System/Library/Developer` *(proposed)* | own prefix | own prefix | — |

Notes:
- The layout has no "share" or "etc" directory for the System domain, so `Resources` and `Preferences` are proposals.
- Keeping the build-only tools in their own directory means they can be removed after the build without touching anything GNUstep runs on.
- Caches and run-time state stay in `/var` (fontconfig's cache, for example).

## What GNUstep needs

Taken from the `configure.ac` checks of the commits Gershwin pins (libs-base, libs-corebase, libs-gui, libs-back), and libs-av's `GNUmakefile.preamble`.

### Build tools (to `/System/Library/Developer`)

| Tool | Needed by | Builds with |
|---|---|---|
| GNU m4 | gmp and nettle (their assembly) | autotools |
| pkgconf | Every component and GNUstep's configure scripts | autotools |
| ninja | meson, and the CMake builds that want it | CMake |
| Python 3 | meson | autotools (no `ensurepip`, no optional modules needed) |
| meson | pixman, cairo (meson-only), and fontconfig if built with meson | run from its source tree with that Python |
| nasm *(amd64 only)* | libjpeg-turbo's SIMD code and FFmpeg's assembly | autotools |

No autoconf, automake, libtool or Perl. Release tarballs ship their generated `configure`, and none of the components below needs Perl. That's one reason OpenSSL isn't in the list: GnuTLS covers TLS for both libs-base and curl.

### Libraries (to `/System/Library`)

In build order. Each library comes after the ones it needs.

| # | Library | Needed by | Uses |
|--:|---|---|---|
| 1 | **zlib** | libs-base, libs-gui, libpng, libxml2, curl, FreeType, GnuTLS, cairo | — |
| 2 | **libffi** | libs-base (NSInvocation) | — |
| 3 | **ICU** | libs-base, libs-corebase, libs-gui (`icu-i18n`, `icu-uc` > 49) | C++ runtime |
| 4 | **libxml2** | libs-base (NSXMLParser, NSXMLDocument) | zlib, ICU (optional) |
| 5 | **libxslt** | libs-base | libxml2 |
| 6 | **gmp** | nettle's public-key code; libs-base (optional) | m4 |
| 7 | **nettle** (+ hogweed) | GnuTLS | gmp, m4 |
| 8 | **GnuTLS** | libs-base (TLS streams); curl | nettle, gmp, zlib; its bundled libtasn1 and libunistring |
| 9 | **curl** (libcurl) | libs-base (NSURLSession) | GnuTLS, zlib. No OpenSSL, libpsl, nghttp2 or brotli. |
| 10 | **libjpeg-turbo** | libs-gui | nasm on amd64 |
| 11 | **libpng** | libs-gui, cairo | zlib |
| 12 | **libtiff** | libs-gui | libjpeg-turbo, zlib |
| 13 | **giflib** | libs-gui | — |
| 14 | **FreeType** | libs-back, cairo, fontconfig | zlib, libpng. No HarfBuzz (avoids the FreeType ↔ HarfBuzz loop). |
| 15 | **expat** | fontconfig | — |
| 16 | **fontconfig** | libs-back, cairo | FreeType, expat |
| 17 | **pixman** | cairo | meson |
| 18 | **cairo** | libs-back (`cairo`, `cairo-ft`, `cairo-xlib`) | pixman, FreeType, fontconfig, libpng, zlib, X client libraries (OS) |
| 19 | **libXft** | libs-back (`xft`) | FreeType, fontconfig, libX11, libXrender (OS). See [One FreeType](#one-freetype-one-fontconfig). |
| 20 | **alsa-lib** *(Linux only)* | libao, flite | — |
| 21 | **libsndfile** | libs-gui (NSSound) | built-in formats only |
| 22 | **libao** | libs-gui (NSSound needs both it and libsndfile) | OSS on NextBSD/FreeBSD, ALSA on Linux |
| 23 | **flite** (+ the kal16 voice) | libs-gui (`say`, the speech server) | OSS or ALSA |
| 24 | **libcups** | libs-gui (printing) | GnuTLS, zlib. The client library only: the print server stays the OS's. |
| 25 | **FFmpeg** | libs-av (`libavformat`, `libavcodec`, `libavutil`) | nasm on amd64. Decoders, demuxers and filters as nextbsd-gnustep-support chooses them. |

Then the GNUstep core itself, in Gershwin's order:

| Core | Uses |
|---|---|
| libdispatch | — |
| tools-make | `--with-layout=gershwin` |
| libobjc2 | libdispatch's blocks runtime |
| libs-base | 1–9, libobjc2, libdispatch |
| libs-corebase | ICU, libs-base |
| libs-gui | ICU, 10–13, 21–24, libs-base |
| libs-back | cairo, FreeType, fontconfig, libXft, X client libraries |
| libs-av | FFmpeg, libs-gui |

### What GNUstep can use but this plan leaves off

These are optional in GNUstep's configure scripts. They stay off unless a reason turns up:

| Library | What it would add |
|---|---|
| Avahi / mDNSResponder (`dns_sd`) | NSNetService (Bonjour). See [Open questions](#open-questions). |
| ImageMagick (`MagickCore`) | Extra image formats in libs-gui |
| aspell | Spell checking |
| pocketsphinx | Speech recognition |
| libicns | `.icns` images |
| libbfd, libiberty, libgcrypt | Stack traces with symbols; libs-base's optional uses of gcrypt |
| zstd | libs-base's optional zstd support |
| fluidsynth | MIDI in libs-av |
| EGL / OpenGL | libs-back's OpenGL contexts (they'd come from the OS's Mesa) |

## The repo

```
gnustep-dependencies/
  GNUmakefile          # the whole build: one target per component
  sources.lock         # name, version, sha256 for every source tarball
  sources/             # the upstream release tarballs (see "Sources: git only")
  components/<name>.mk # how each component configures, builds and checks
  patches/<name>/      # patches, applied in order, each stating its origin
  checks/              # the install checks
```

### Sources: git only

The OS gives git but no `curl` or `wget` binary. So sources come with the repo:
- **Upstream release tarballs**, as published, in `sources/`, each listed in `sources.lock` with its SHA-256. `gmake` refuses a tarball whose hash doesn't match.
- Release tarballs, not upstream git trees. Tarballs ship the generated `configure` scripts, so no autotools or Perl are needed on the build machine. If a patch has to change `configure.ac`, regenerate in the repo and commit the result.
- If `xz` turns out to be missing anywhere, store `.tar.gz` copies and record both hashes.

A separate `gnustep-dependencies-sources` repo (or git LFS) keeps the tarballs out of the main repo's history, if size becomes a problem.

### The GNUmakefile

One make target per component. Its prerequisites are the components it needs, so `gmake -j` builds independent ones in parallel. A stamp file marks each finished component, so re-running `gmake` only rebuilds what changed.

A sketch:

```make
SYSTEM  := /System/Library
LIBDIR  := $(SYSTEM)/Libraries
INCDIR  := $(SYSTEM)/Headers
TOOLDIR := $(SYSTEM)/Tools
DEVDIR  := $(SYSTEM)/Developer
STAMPS  := .build/stamps

# Only clang; only our headers and libraries first; every binary finds
# /System/Library/Libraries through its own RUNPATH.
export CC        := clang
export CXX       := clang++
export PATH      := $(DEVDIR)/Tools:$(TOOLDIR):$(PATH)
export CPPFLAGS  := -I$(INCDIR)
export LDFLAGS   := -L$(LIBDIR) -Wl,-rpath,$(LIBDIR) -Wl,--enable-new-dtags
export PKG_CONFIG        := $(DEVDIR)/Tools/pkgconf
export PKG_CONFIG_LIBDIR := $(LIBDIR)/pkgconfig:$(X_PKGCONFIG_DIRS)

AUTOTOOLS_DIRS := --prefix=$(SYSTEM) --libdir=$(LIBDIR) --includedir=$(INCDIR) \
                  --bindir=$(TOOLDIR) --sbindir=$(TOOLDIR) \
                  --datarootdir=$(SYSTEM)/Resources --sysconfdir=$(SYSTEM)/Preferences \
                  --mandir=$(SYSTEM)/Documentation/man --disable-static
CMAKE_DIRS     := -DCMAKE_INSTALL_PREFIX=$(SYSTEM) -DCMAKE_INSTALL_LIBDIR=Libraries \
                  -DCMAKE_INSTALL_INCLUDEDIR=Headers -DCMAKE_INSTALL_BINDIR=Tools \
                  -DCMAKE_PREFIX_PATH=$(SYSTEM) -DCMAKE_INSTALL_RPATH=$(LIBDIR)
MESON_DIRS     := --prefix=$(SYSTEM) --libdir=Libraries --includedir=Headers --bindir=Tools

include components/*.mk          # each adds its target and prerequisites

all: libs-av                     # the last core library pulls in everything
```

And one component:

```make
# components/libpng.mk
$(STAMPS)/libpng: $(STAMPS)/zlib $(STAMPS)/pkgconf
	$(call unpack,libpng)
	cd .build/libpng && ./configure $(AUTOTOOLS_DIRS) --disable-tools
	$(MAKE) -C .build/libpng
	$(MAKE) -C .build/libpng install DESTDIR=$(CURDIR)/.build/root/libpng
	$(call check_and_copy,libpng)     # checks, then copies into /System
	touch $@
```

Each component is first installed into its own `DESTDIR` staging root, then checked, then copied into `/System`. That gives:
- a file list per component, so `gmake uninstall-<name>` can remove exactly what it installed;
- a chance to refuse anything that would land outside `/System`.

### What differs per OS

Very little, on purpose:

| | NextBSD | FreeBSD | Debian / Devuan | Arch |
|---|---|---|---|---|
| X `.pc` directory (`X_PKGCONFIG_DIRS`) | `/usr/X11/lib/pkgconfig` | `/usr/local/libdata/pkgconfig` | `/usr/lib/<triple>/pkgconfig`, `/usr/share/pkgconfig` | `/usr/lib/pkgconfig`, `/usr/share/pkgconfig` |
| Sound for libao and flite | OSS | OSS | ALSA (alsa-lib built here) | ALSA (alsa-lib built here) |
| C++ runtime | libc++ | libc++ | libstdc++ | libstdc++ |
| iconv | libc | libc | glibc | glibc |
| `config.guess` | needs to be told it's FreeBSD (as gershwin-developer already does) | — | — | — |

The X `.pc` directories on FreeBSD and Linux also hold the `.pc` files of everything else the OS has installed. Putting `/System/Library/Libraries/pkgconfig` **first** in `PKG_CONFIG_LIBDIR` makes ours win. The checks below catch anything that still slips through.

## Pitfalls and how to handle them

### One FreeType, one fontconfig

libXft links FreeType and fontconfig. If libs-back used the OS's libXft while cairo used `/System`'s FreeType, one process would load two FreeTypes. Building libXft into `/System` keeps it to one. It's the only X library on GNUstep's list that links font libraries. The others (libX11, libxcb, libXext, libXrender, …) link only each other, so they can stay the OS's.

### Same library, same soname, in one process

GNUstep processes load the OS's X client libraries. Sometimes they also load other OS libraries, for example Mesa for OpenGL, which on Linux links zlib, expat and zstd. When an OS library needs `libz.so.1` and `/System`'s `libz.so.1` is already loaded, the dynamic linker hands it `/System`'s copy.

The rule: for libraries an OS library might also use (zlib, expat, libffi), keep `/System`'s version **at least as new as the newest OS's**, so anything built against the OS copy still finds every symbol it expects. Check it on Arch, which has the newest versions.

### RUNPATH, not a system-wide linker path

Every library and program in `/System` gets `RUNPATH=/System/Library/Libraries`. A RUNPATH applies only to the object that carries it, so each `/System` library must have its own.

Don't add `/System/Library/Libraries` to `ld.so.conf` or FreeBSD's `ldconfig` paths. That would put `/System`'s copies in front of the OS's for every program on the machine.

### Headers the OS already has

Arch installs headers with every package, and FreeBSD ports put them in `/usr/local/include`. If a configure script can't find a `/System` library, it can quietly use the OS's instead. `-I/System/Library/Headers` first in `CPPFLAGS` and the restricted `PKG_CONFIG_LIBDIR` prevent most of this. The link check below catches the rest.

### ALSA's configuration on Linux

The OS configures ALSA in `/usr/share/alsa`, and its plugins (PipeWire's or PulseAudio's ALSA plugin) live in the OS's library directory. A `/System` alsa-lib must read those, or sound would bypass PipeWire. Build it with `--with-configdir=/usr/share/alsa` and the OS's plugin directory.

### fontconfig's fonts

`/System/Library/Preferences/fonts/fonts.conf` lists:
- the OS's font directories (`/usr/share/fonts` on Linux, `/usr/local/share/fonts` on FreeBSD, `/usr/X11/lib/X11/fonts` on NextBSD);
- `/System/Library/Fonts` for Gershwin's own.

### CA certificates

GnuTLS and curl use the OS's certificate store, via `--with-default-trust-store-file` or `-dir`:
- `/etc/ssl/certs/ca-certificates.crt` on Debian and Devuan;
- `/etc/ssl/certs/ca-certificates.crt` (from `/etc/ca-certificates`) on Arch;
- `/etc/ssl/certs` on FreeBSD and NextBSD.

It differs per OS, so it's one of the few per-OS settings.

## Checks

`gmake check` runs after each component, before it's copied into `/System`, the way nextbsd-gnustep-support checks its staging:

1. **Everything is under `/System`.** Nothing in the staging root outside `/System/Library`.
2. **Every library and program resolves inside `/System` or to an allowed OS library.** `ldd` on each ELF file: every resolved path is under `/System/Library/Libraries`, or is on the allowed list. Nothing is "not found". The allowed list is the C library, libm, libpthread, libdl, librt, the C++ runtime, libgcc_s and the X client libraries.
3. **Every ELF file has the RUNPATH** `/System/Library/Libraries`.
4. **`.pc` files** say `prefix=/System/Library` and name no `/usr/local` or build directory.
5. **Sonames** are the upstream ones (`libpng16.so.16`, `libgnutls.so.30`, …).

## Open questions

- **Bonjour.** libs-base's NSNetService needs `dns_sd`. NextBSD has Apple's mDNSResponder in its base. On Linux, the running daemon is usually Avahi, whose `dns_sd` compatibility library talks to it. Apple's `libdns_sd` would need Apple's `mdnsd` running instead. Leave NSNetService off at first?
- **`Resources`, `Preferences` and `Developer`.** The proposed homes for data, configuration and build-only tools. Do they fit Gershwin's layout, or does the layout need new entries?
- **Is XLibre enough?** It's assumed to bring the X client libraries with their headers. Where it doesn't (for example only the server is installed), the repo could build libX11, libxcb and friends too. That's a bigger job, needing xorgproto and xcb-proto, and Python for xcbgen.
- **NextBSD's base already has** ICU, libxml2, libxslt, libffi, curl and zlib, and NextBSD-gnustep-support has most of the rest. Build them anyway, so NextBSD is the same as everyone else? Or let NextBSD skip components its base provides?
- **Where the tarballs live**: in the repo, in a sources repo, or in git LFS.

## A possible first experiment

1. A fresh Debian VM with only `clang`, `make`, `cmake`, `git` and the X client development files.
2. Build the build tools and components 1–9 (zlib through curl), then libdispatch, tools-make, libobjc2 and libs-base.
3. Run the checks, then a small Foundation tool that fetches an HTTPS URL with NSURLSession and parses XML with NSXMLParser.
4. Add 10–25, then libs-gui, libs-back and libs-av, and open a GNUstep app.
5. Repeat unchanged on Arch, FreeBSD and NextBSD, then Devuan.
