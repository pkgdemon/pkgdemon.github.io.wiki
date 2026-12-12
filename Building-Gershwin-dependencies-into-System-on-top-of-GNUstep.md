# Building Gershwin's dependencies into /System on top of GNUstep

**Status: a plan to explore. Nothing here is built yet.**

This is the second half of [Building every GNUstep dependency into /System](Vendoring-GNUstep-support-libraries-across-distributions). That plan's repo builds everything **GNUstep** needs into `/System`. This plan is a **second repo** for what **Gershwin** adds on top: libraries that GNUstep itself doesn't need, but Gershwin's apps and components do (squashfs for Workspace, SANE for Scanner, poppler for Preview, …).

It works the same way:
- the OS provides the build tools (clang, gmake, cmake, git, pkgconf, meson, ninja, m4, nasm), the display stack (XLibre, Mesa, FreeType, fontconfig, pixman) and sound; none of that is built here or shipped in `/System`;
- release tarballs pinned in `sources.lock`;
- one top-level `GNUmakefile`, `gmake && gmake install`;
- the same `/System/Library` directories, RUNPATH and checks.

The only new requirement is that the GNUstep repo has already been built and installed. Its libraries (zlib, GnuTLS, curl, libpng, cairo, …) are what this repo builds on, together with the OS's build tools and display stack.

## Where the list comes from

gershwin-developer's `Library/OSSupport/<os>.txt` lists what each OS installs for Gershwin today: Arch 43 entries, Debian and Devuan 75 each, FreeBSD 50. Each entry falls into one of six groups:

| Group | Meaning |
|---|---|
| **GNUstep repo** | Already built by the first repo. |
| **This repo** | Built here: Gershwin needs it, GNUstep doesn't. |
| **OS: build tools** | The OS's compiler and build tools. Never built here, never in `/System`. |
| **OS: X** | Part of XLibre or the X client libraries, or an X tool. Stays with the OS, like libX11. |
| **OS: system** | Belongs to the OS: PAM, FUSE, sudo, the daemons. Can't sensibly live in `/System`. |
| **Not needed** | Covered by the GNUstep repo, or no longer used. |

## Built by this repo

| Library | Version source | Used by | Uses (from `/System` unless noted) | Lists it's in today |
|---|---|---|---|---|
| **sqlite** | release tarball (autoconf bundle) | Workspace's metadata index (GWMetadata, gmds) and PackageManager | — | Arch, Debian, FreeBSD |
| **squashfs-tools-ng** (libsquashfs only) | release tarball | Workspace (AppImage icons) and gershwin-components' `make_services` | zlib, xz, zstd | Debian, FreeBSD |
| **xz** (liblzma), **zstd** | release tarballs | squashfs-tools-ng (AppImages are usually zstd), libarchive | — | (via other packages) |
| **libarchive** | release tarball | Workspace (GWMetaArchive, the Inspector's ArchiveViewer), DiskUtility, CreateLiveMediaAssistant | zlib, xz, zstd, expat or libxml2 | Debian |
| **lcms2** | release tarball | ColorAssistant and the Color pane | — | Arch, Debian, FreeBSD |
| **poppler** (core + poppler-cpp) | release tarball | Preview | libjpeg-turbo, libpng, libtiff, zlib; FreeType and fontconfig (OS) | (NextBSD only, today) |
| **sane-backends** | release tarball | Scanner | libjpeg-turbo, libpng, libtiff; libusb (OS) | Arch, Debian, FreeBSD |
| **libvncserver** (libvncclient) | release tarball | RemoteDesktop and BhyveAssistant (`VNCClient.m`) | zlib, libjpeg-turbo, libpng, GnuTLS | FreeBSD |
| **FreeRDP** | release tarball | RemoteDesktop | many: needs its own check | FreeBSD |
| **xdotool** | release tarball | Whisper's typing | libX11, libXtst, libXinerama, libxkbcommon (OS: X) | Arch, Debian, FreeBSD |
| **patchelf** | release tarball | make_appimage (`InterpreterDeployer`) and Whisper's `build-whisper.sh` | C++ runtime (OS) | Debian |

Two components already vendor their own code and need nothing here:
- **SVG:** gershwin-components builds the lunasvg copy in its own tree (`ThirdParty/lunasvg`).
- **AppImage icon extraction:** done in-process with libsquashfs, so no mounting is needed.

### The xcb utility libraries

Gershwin's window manager uses xcb-util, xcb-util-wm (EWMH, ICCCM), xcb-util-cursor and others: `libxcb-ewmh`, `libxcb-icccm`, `libxcb-cursor`, `libxcb-util`, `libxcb-shape`, `libxcb-xfixes`, `libxcb-shm`, `libxcb-randr`, `libxcb-xinerama`, `libxkb`, `libxcb-composite`, `libxcb-damage`, `libxcb-present`, among others.

They're X client libraries, so they should come with the OS's X, like libxcb itself. If an OS's XLibre doesn't include the xcb-util family, this repo can build them. They need only libxcb and are small autotools builds.

## Staying with the OS

| What | Group | Why |
|---|---|---|
| **Build tools:** `base-devel` / `build-essential`, `clang` / `llvm`, `make` / `gmake`, `cmake` / `cmake-core`, `pkgconf`, meson, ninja, m4, nasm, git | OS: build tools | The OS's toolchain. Nothing is built here. |
| X tools: `xrandr`, `xset`, `setxkbmap`, `xinput`, `xmodmap`, `xbacklight`, `xcalib`, `x11-xserver-utils` | OS: X | X utilities that ship with XLibre. |
| libXcomposite, libXtst, libXrandr, libXcursor, libXt, libXft, libxcb, libxkbcommon, the xcb-util family | OS: X | X client libraries. |
| Xephyr or Xnest | OS: X | gershwin-nested-session's nested X server. |
| **libusb** | OS: system | SANE's USB access. NextBSD and FreeBSD have it in base; on Linux it's the OS's `libusb-1.0` with its headers. |
| **PAM** headers and library | OS: system | LoginWindow authenticates through the OS's PAM stack. On Debian and Devuan the headers are `libpam0g-dev`; NextBSD and FreeBSD have them in base. |
| **FUSE** and squashfuse | OS: system | Mounting AppImages needs the kernel's FUSE. |
| **D-Bus** | OS: system (and optional) | Menu's importers for non-GNUstep apps, Keychain (Secret Service), and Workspace's FileManager1 interface. Already optional in Gershwin. Use the OS's bus where one exists; build without it elsewhere, as NextBSD does. |
| **Avahi** / mDNSResponder | OS: system | A daemon. The same open question as on the GNUstep page. |
| **ALSA's** server parts: `alsa-utils`, `alsa-seq-server` | OS: system | Daemons and admin tools. The ALSA library is the OS's too (see the GNUstep page). networkmidid's MIDI support is optional. |
| CUPS scheduler | OS: system | The print server. libcups is in the GNUstep repo. |
| sudo, net-tools, wget | OS: system | Admin tools, not libraries. |
| OpenSSL (`libssl-dev`, `openssl`) | Not needed, probably | Debian's list has it, but a code search of the gershwin-desktop repos finds no OpenSSL calls (`SSL_CTX_new`). GnuTLS and curl in `/System` don't use it. |

## Not needed in the new setup

| Entry | Why |
|---|---|
| `autoconf`, `automake`, `libtool`, `patch` | Release tarballs have generated `configure`. Patches are applied by `git apply`. |
| `curl` / `libcurl4-openssl-dev` | libcurl (GnuTLS) is in the GNUstep repo. |
| `libjpeg`, `libtiff`, `libpng`, `giflib`, `gnutls`, `libxml2`, `libxslt`, `libffi`, `icu`, `cairo`, `flite`, `libao`, `libsndfile`, FFmpeg, `cups` (client) | All in the GNUstep repo. |
| `icnsutils` / `libicns` | Only if something still converts `.icns`. libs-gui's libicns support is off in the GNUstep plan. |
| `portaudio`, `freeglut` | A code search of the gershwin-desktop repos finds no use (`Pa_Initialize`, `glutInit`). Drop them unless something turns up. |
| `libintl` | Only Menu's GTK key names use it, and it's optional already. glibc has gettext; NextBSD and FreeBSD can build without it. |

## The repo

The same shape as the GNUstep repo:

```
gershwin-dependencies/
  GNUmakefile
  sources.lock
  sources/
  components/<name>.mk
  patches/<name>/
  checks/
```

The `GNUmakefile` starts by checking that the GNUstep repo's work is in place: `/System/Library/Libraries/pkgconfig/gnutls.pc`, and `cairo.pc`. It refuses to start otherwise. It reuses the same `PKG_CONFIG_LIBDIR`, `CPPFLAGS`, `LDFLAGS` and install-directory settings.

The simplest way is to share them: a small `dependencies.make` the GNUstep repo installs into `/System/Library/Makefiles`, beside gnustep-make's own files, and this repo includes. That keeps the two repos' settings from drifting apart.

### Order

1. xz, zstd, sqlite, lcms2
2. libarchive, squashfs-tools-ng
3. sane-backends
4. poppler
5. xdotool, patchelf
6. libvncserver, FreeRDP

Then gershwin-developer builds Gershwin's own repos (Workspace, gershwin-components, gershwin-system, the window manager, the apps) against `/System`. The `OSSupport` lists then shrink to the OS's build packages, XLibre, and the "OS: system" items above.

## Checks

The same five checks as the GNUstep repo: everything under `/System`, every library resolved inside `/System` or to an allowed OS library, RUNPATH, `.pc` files, sonames.

The allowed OS libraries grow by exactly what this page keeps with the OS:
- PAM (`libpam`);
- libusb (SANE);
- FUSE (`libfuse`), if anything here links it;
- D-Bus (`libdbus-1`), where it's used;
- the extra X client libraries (libXtst, libXinerama, the xcb-util family).

## Open questions

- **portaudio and freeglut** are in the lists, but a code search finds nothing that uses them. Confirm, then drop them from the lists.
- **FreeRDP** is large and has many dependencies of its own. If a component needs it, it might deserve its own plan.
- **OpenSSL:** a code search finds no use. Confirm nothing links it, then drop it from Debian's list.
- **SANE on Linux** needs the SCSI generic (`sg`) interface for SCSI scanners, and udev rules so users can open USB scanners. The udev part belongs to the OS.
- **D-Bus:** build Gershwin with it wherever the OS has a bus, or without it everywhere, for one consistent build?

## A possible first experiment

On the Debian VM from the GNUstep plan's experiment, after GNUstep is in `/System`:
1. build xz, zstd and squashfs-tools-ng;
2. build Workspace against them;
3. confirm it shows an AppImage's icon.

Then add poppler and open a PDF in Preview.
