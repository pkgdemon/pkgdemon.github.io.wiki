# Building every GNUstep dependency into /System

**Status: a plan to explore. Nothing here is built yet.**

The idea: on NextBSD, FreeBSD, Arch, Debian and Devuan, the OS provides the **tools to build** and the **display stack**. One repo with a top-level `GNUmakefile` then builds the **libraries GNUstep needs** from source, with plain `gmake` and `gmake install`, into `/System`. The GNUstep core libraries build next, against them.

Nothing the OS provides is built by the repo or shipped in `/System`.

This page covers **GNUstep only**: what tools-make, libobjc2, libdispatch, libs-base, libs-corebase, libs-gui, libs-back and libs-av need. What Gershwin needs on top of that (squashfs, SANE, poppler, …) is a second repo with its own plan: [Building Gershwin's dependencies into /System on top of GNUstep](Building-Gershwin-dependencies-into-System-on-top-of-GNUstep).

## The split

| From the OS (never built here, never in `/System`) | Built by this repo into `/System` |
|---|---|
| **Build tools:** clang, gmake, cmake, git, pkgconf, meson, ninja (and the Python meson runs on), m4, nasm | The libraries GNUstep links ([list below](#built-into-system)) |
| **Display stack:** XLibre (server and X client libraries, including libXft and the xcb libraries), Mesa, libdrm, and what they're built on: pixman, FreeType, fontconfig | GNUstep itself: libdispatch, tools-make, libobjc2, libs-base, libs-corebase, libs-gui, libs-back, libs-av |
| **Sound:** OSS (NextBSD, FreeBSD); ALSA's library and its PipeWire or PulseAudio plugins (Linux) | |
| **The base system:** the C library, the C++ runtime, iconv, the CA certificates | |

On Debian, Devuan and Arch, "from the OS" means the development files as well: the X, Mesa, FreeType, fontconfig, pixman and ALSA headers and `.pc` files. On NextBSD it's NextBSD-toolchain, NextBSD-xlibre, NextBSD-xlibs, NextBSD-mesa and NextBSD-displayserver-support. On FreeBSD it's the corresponding packages.

### Why the display stack's own libraries stay with the OS

FreeType, fontconfig and pixman belong with the display stack: the X server, libXft and Mesa are built on them. If `/System` had its own copies, a GNUstep process would load both, the OS's through libXft and `/System`'s through cairo. Taking them from the OS means one copy of each. cairo stays in `/System`, as it is in nextbsd-gnustep-support, and links the OS's pixman, FreeType, fontconfig and X libraries.

## Where everything goes in /System

Gershwin's tools-make layout (`--with-layout=gershwin`) already defines the directories, and Gershwin's binaries already carry a RUNPATH to `/System/Library/Libraries`. The dependencies install into the same places:

| What | Directory | autotools | CMake (prefix `/System/Library`) | meson (prefix `/System/Library`) |
|---|---|---|---|---|
| Shared libraries, `.pc` files | `/System/Library/Libraries` (`.pc` in `Libraries/pkgconfig`) | `--libdir` | `CMAKE_INSTALL_LIBDIR=Libraries` | `--libdir=Libraries` |
| Headers | `/System/Library/Headers` | `--includedir` | `CMAKE_INSTALL_INCLUDEDIR=Headers` | `--includedir=Headers` |
| Programs (`ffmpeg`, `curl`, …) | `/System/Library/Tools` | `--bindir`, `--sbindir` | `CMAKE_INSTALL_BINDIR=Tools` | `--bindir=Tools` |
| Man pages | `/System/Library/Documentation/man` | `--mandir` | `CMAKE_INSTALL_MANDIR=…` | `--mandir=…` |
| Data files (ICU data, …) | `/System/Library/Resources` *(proposed)* | `--datarootdir` | `CMAKE_INSTALL_DATAROOTDIR=Resources` | `--datadir=Resources` |
| Configuration | `/System/Library/Preferences` *(proposed)* | `--sysconfdir` | `CMAKE_INSTALL_SYSCONFDIR=Preferences` | `--sysconfdir=Preferences` |

The layout has no "share" or "etc" directory for the System domain, so `Resources` and `Preferences` are proposals.

## What GNUstep needs

Taken from the `configure.ac` checks of the commits Gershwin pins (libs-base, libs-corebase, libs-gui, libs-back), and libs-av's `GNUmakefile.preamble`.

### Built into /System

In build order. Each library comes after the ones it needs.

| # | Library | Needed by | Uses ("OS" = from the OS) |
|--:|---|---|---|
| 1 | **zlib** | libs-base, libs-gui, libpng, libxml2, curl, GnuTLS, cairo | — |
| 2 | **libffi** | libs-base (NSInvocation) | — |
| 3 | **ICU** | libs-base, libs-corebase, libs-gui (`icu-i18n`, `icu-uc` > 49) | C++ runtime (OS) |
| 4 | **libxml2** | libs-base (NSXMLParser, NSXMLDocument) | zlib, ICU (optional) |
| 5 | **libxslt** | libs-base | libxml2 |
| 6 | **gmp** | nettle's public-key code; libs-base (optional) | m4 (OS) |
| 7 | **nettle** (+ hogweed) | GnuTLS | gmp, m4 (OS) |
| 8 | **GnuTLS** | libs-base (TLS streams); curl | nettle, gmp, zlib; its bundled libtasn1 and libunistring |
| 9 | **curl** (libcurl) | libs-base (NSURLSession) | GnuTLS, zlib. No OpenSSL, libpsl, nghttp2 or brotli. |
| 10 | **libjpeg-turbo** | libs-gui | nasm on amd64 (OS) |
| 11 | **libpng** | libs-gui, cairo | zlib |
| 12 | **libtiff** | libs-gui | libjpeg-turbo, zlib |
| 13 | **giflib** | libs-gui | — |
| 14 | **cairo** | libs-back (`cairo`, `cairo-ft`, `cairo-xlib`) | libpng, zlib; pixman, FreeType, fontconfig and the X client libraries (OS); meson (OS) |
| 15 | **libsndfile** | libs-gui (NSSound) | built-in formats only |
| 16 | **libao** | libs-gui (NSSound needs both it and libsndfile) | OSS, or ALSA (OS) on Linux |
| 17 | **flite** (+ the kal16 voice) | libs-gui (`say`, the speech server) | OSS, or ALSA (OS) on Linux |
| 18 | **libcups** | libs-gui (printing) | GnuTLS, zlib. The client library only: the print server stays the OS's. |
| 19 | **FFmpeg** | libs-av (`libavformat`, `libavcodec`, `libavutil`) | nasm on amd64 (OS). Decoders, demuxers and filters as nextbsd-gnustep-support chooses them. |

No OpenSSL: GnuTLS covers TLS for both libs-base and curl.

Then the GNUstep core itself, in Gershwin's order:

| Core | Uses |
|---|---|
| libdispatch | — |
| tools-make | `--with-layout=gershwin` |
| libobjc2 | libdispatch's blocks runtime |
| libs-base | 1–9, libobjc2, libdispatch |
| libs-corebase | ICU, libs-base |
| libs-gui | ICU, 10–13, 15–18, libs-base |
| libs-back | cairo; FreeType, fontconfig, libXft and the X client libraries (OS) |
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
| EGL / OpenGL | libs-back's OpenGL contexts. These would be the OS's Mesa, not built here. |

## The repo

```
gnustep-dependencies/
  GNUmakefile          # the whole build: one target per component
  sources.lock         # name, version, sha256 for every source tarball
  components/<name>.mk # how each component configures, builds and checks
  patches/<name>/      # patches, applied in order, each stating its origin
  checks/              # the install checks
```

### Sources

- **Upstream release tarballs, pinned:** each listed in `sources.lock` with its URL and SHA-256. `gmake fetch` downloads them and refuses one whose hash doesn't match. Or keep them in a sources repo cloned with git.
- **Release tarballs, not git trees,** because they ship their generated `configure` scripts. If a patch has to change `configure.ac`, regenerate in the repo and commit the result.

### The GNUmakefile

One make target per component. Its prerequisites are the components it needs, so `gmake -j` builds independent ones in parallel. A stamp file marks each finished component, so re-running `gmake` only rebuilds what changed.

A sketch:

```make
SYSTEM  := /System/Library
LIBDIR  := $(SYSTEM)/Libraries
INCDIR  := $(SYSTEM)/Headers
TOOLDIR := $(SYSTEM)/Tools
STAMPS  := .build/stamps

# The OS's clang and build tools; our headers and libraries first; every
# binary finds /System/Library/Libraries through its own RUNPATH.
export CC        := clang
export CXX       := clang++
export CPPFLAGS  := -I$(INCDIR)
export LDFLAGS   := -L$(LIBDIR) -Wl,-rpath,$(LIBDIR) -Wl,--enable-new-dtags
# /System's .pc files first, then the OS's (X, Mesa, FreeType, fontconfig,
# pixman, ALSA).
export PKG_CONFIG_PATH   :=
export PKG_CONFIG_LIBDIR := $(LIBDIR)/pkgconfig:$(OS_PKGCONFIG_DIRS)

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
$(STAMPS)/libpng: $(STAMPS)/zlib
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
| OS `.pc` directories (`OS_PKGCONFIG_DIRS`) | `/usr/libdata/pkgconfig`, `/usr/X11/lib/pkgconfig` | `/usr/libdata/pkgconfig`, `/usr/local/libdata/pkgconfig` | `/usr/lib/<triple>/pkgconfig`, `/usr/share/pkgconfig` | `/usr/lib/pkgconfig`, `/usr/share/pkgconfig` |
| Sound for libao and flite | OSS | OSS | ALSA | ALSA |
| C++ runtime | libc++ | libc++ | libstdc++ | libstdc++ |
| CA certificates (GnuTLS, curl) | `/etc/ssl/certs` | `/etc/ssl/certs` | `/etc/ssl/certs/ca-certificates.crt` | `/etc/ssl/certs/ca-certificates.crt` |
| `config.guess` | needs to be told it's FreeBSD (as gershwin-developer already does) | — | — | — |

The OS `.pc` directories also hold `.pc` files for libraries `/System` builds itself, such as `zlib.pc` or `libpng16.pc`, if the OS has them. Putting `/System/Library/Libraries/pkgconfig` **first** makes ours win. The checks below catch anything that still slips through.

## Pitfalls

### Same library, same soname, in one process

A GNUstep process loads `/System`'s libraries and the OS's display stack. Some OS libraries link libraries `/System` also builds. For example, the OS's FreeType links its zlib and libpng, and Mesa links zlib. If `/System`'s `libz.so.1` is loaded first, an OS library that needs `libz.so.1` gets `/System`'s copy.

The rule: for libraries the OS display stack also uses (zlib, libpng), keep `/System`'s version **at least as new as the newest OS's**. Then anything built against the OS copy still finds every symbol it expects. Check it on Arch, which has the newest versions.

### RUNPATH, not a system-wide linker path

Every library and program in `/System` gets `RUNPATH=/System/Library/Libraries`. A RUNPATH applies only to the object that carries it, so each `/System` library must have its own.

Don't add `/System/Library/Libraries` to `ld.so.conf` or FreeBSD's `ldconfig` paths. That would put `/System`'s copies in front of the OS's for every program on the machine.

### Headers the OS already has

Arch installs headers with every package, and FreeBSD packages put them in `/usr/local/include`. If a configure script can't find a `/System` library, it can quietly use the OS's instead. `-I/System/Library/Headers` first in `CPPFLAGS` and `/System`'s `.pc` directory first prevent most of this. The link check below catches the rest.

## Checks

`gmake check` runs after each component, before it's copied into `/System`, the way nextbsd-gnustep-support checks its staging:

1. **Everything is under `/System`.** Nothing in the staging root outside `/System/Library`.
2. **Every library and program resolves inside `/System` or to the OS's allowed libraries.** `ldd` on each ELF file: every resolved path is under `/System/Library/Libraries`, or is on the allowed list. Nothing is "not found". The allowed list:
   - the C library, libm, libpthread, libdl, librt, the C++ runtime and libgcc_s;
   - the display stack: X client libraries, Mesa, libdrm, pixman, FreeType, fontconfig;
   - ALSA (Linux).
3. **Every ELF file has the RUNPATH** `/System/Library/Libraries`.
4. **`.pc` files** say `prefix=/System/Library` and name no `/usr/local` or build directory.
5. **Sonames** are the upstream ones (`libpng16.so.16`, `libgnutls.so.30`, …).

## Open questions

- **Bonjour.** libs-base's NSNetService needs `dns_sd`. NextBSD has Apple's mDNSResponder in its base; on Linux the running daemon is usually Avahi, with its own `dns_sd` compatibility library. Both are OS services, so take `dns_sd` from the OS where it exists, and leave NSNetService off where it doesn't?
- **`Resources` and `Preferences`.** The proposed homes for data and configuration. Do they fit Gershwin's layout, or does the layout need new entries?
- **NextBSD's base already has** ICU, libxml2, libxslt, libffi, curl and zlib, and NextBSD-gnustep-support has most of the rest. Build them anyway, so NextBSD is the same as everyone else? Or let NextBSD skip components its base provides?
- **zlib and libpng** are used by both `/System` and the OS's display stack. Build them anyway (with the version rule above), or take them from the OS like FreeType?

## A possible first experiment

1. A fresh Debian VM with the OS's build tools (clang, make, cmake, git, pkgconf, meson, ninja, m4, nasm) and the XLibre and Mesa development files.
2. Build components 1–9 (zlib through curl), then libdispatch, tools-make, libobjc2 and libs-base.
3. Run the checks, then a small Foundation tool that fetches an HTTPS URL with NSURLSession and parses XML with NSXMLParser.
4. Add 10–19, then libs-gui, libs-back and libs-av, and open a GNUstep app.
5. Repeat unchanged on Arch, FreeBSD and NextBSD, then Devuan.
