# Vendoring GNUstep's support libraries across distributions

**Status: ideas to explore. Nothing here is built yet.**

On NextBSD, the libraries GNUstep needs come from one place: [nextbsd-gnustep-support](https://github.com/nextbsd/nextbsd-gnustep-support). That repo cross-builds them from pinned upstream sources, with only the features the desktop uses. This page explores doing the same for **Arch, Debian, Devuan, FreeBSD and NextBSD**. The goal is to build the support libraries once per target, install them alongside GNUstep, and stop depending on each OS's packages for them.

## Why

Today each Gershwin target installs these libraries from its own packages, listed in gershwin-developer's `Library/OSSupport/<os>.txt`:

| List | Entries | Notes |
|---|--:|---|
| `arch.txt` | 43 | Arch package names |
| `debian.txt` | 75 | Debian names, mostly `-dev` packages |
| `devuan.txt` | 75 | Identical to Debian's |
| `freebsd.txt` | 50 | FreeBSD ports |
| `nextbsd.txt` | — | Being replaced by NextBSD's own packages ([NextBSD replacing FreeBSD packaging for Gershwin](NextBSD-replacing-FreeBSD-packaging-for-Gershwin)) |

That means:
- **Four lists to keep in sync** for the same set of libraries, each with different names (`libpng-dev`, `libpng`, `png`).
- **Different versions on every OS.** A GNUstep fix tested against one distribution's FFmpeg or cairo can behave differently on another's.
- **Different features on every OS.** Each distribution decides what its cairo, FFmpeg or SANE is built with, and what those pull in: D-Bus, Avahi, GLib, PulseAudio and their dependency chains.
- **Builds can break when a distribution moves on.** For example, a library gets renamed (`libtiff5-dev`), or a new major version lands in a rolling release.

NextBSD already showed what the alternative buys: the same desktop in a **52% smaller ISO**, with the same build on every machine.

## What nextbsd-gnustep-support does today

It's a single script, `build-gnustep-support.sh`. It builds **16 components** for one architecture (amd64 or arm64):

| Component | Version | Installs |
|---|---|---|
| giflib | 6.1.3 | `libgif.so.7` |
| libjpeg-turbo | 3.2.0 | `libjpeg.so.8` |
| libpng | 1.6.59 | `libpng16.so.16` |
| gmp | 6.3.0 | `libgmp.so.10` |
| libsndfile | 1.2.2 | `libsndfile.so.1` |
| libao | 1.2.0 | `libao.so.4` (OSS output) |
| sqlite | 3.54.1 | `libsqlite3.so.0` |
| libtiff | 4.7.2 | `libtiff.so.6` |
| nettle | 3.10.2 | `libnettle.so.8`, `libhogweed.so.6` |
| GnuTLS | 3.8.13 | `libgnutls.so.30` |
| cairo | 1.18.6 | `libcairo.so.2` (in `/usr/X11`) |
| flite | 2.2 | `libflite*.so.1`, one voice |
| FFmpeg | 9.0.2 | `libav*`, `libsw*` and the `ffmpeg` command |
| squashfs-tools-ng | 1.3.2 | `libsquashfs.so.1` |
| poppler | 26.11.0 | `libpoppler.so.166`, `libpoppler-cpp.so.3` |
| sane-backends | 1.4.0 | `libsane.so.1`, 12 backends, `scanimage` |

How it works, and which parts carry over to other targets:

1. **Pinned sources.** `sources.lock` lists each upstream release tarball with its SHA-256. The build refuses anything that doesn't match. No distribution packages or ports are used.
2. **Patches.** `patches/<name>/series`, each patch stating where it came from.
3. **Upstream build systems, cross-compiled.** Autotools, CMake or meson, driven by a per-architecture cross file (`cross/autotools/<arch>.site`, `cross/cmake/<arch>.cmake`, `cross/meson/<arch>.ini`), using clang/lld against a **sysroot** of the target OS.
4. **Staging checks.** Before a component is copied into the sysroot (for later components) and into the output (`$DESTDIR`), the script checks it:
   - every library has the expected soname;
   - every library links only to an allowed list;
   - nothing has an RPATH;
   - no `.pc` file names `/usr/local` or a build-host path;
   - nothing overwrites a file of the base system.
5. **Features chosen once.** No D-Bus, Avahi or GLib anywhere. FFmpeg includes only the decoders, formats and filters GNUstep, Player, Whisper and screen recording use.

Steps 1, 2, 4 and 5 don't depend on NextBSD. Step 3 does, but only through the sysroot and the cross files. That is the opening for other targets.

## How the targets get these libraries today

| Component | Arch | Debian / Devuan | FreeBSD | NextBSD |
|---|---|---|---|---|
| giflib | `giflib` | `libgif-dev` | `giflib` | gnustep-support |
| libjpeg-turbo | `libjpeg-turbo` | `libturbojpeg0-dev` | `jpeg-turbo` | gnustep-support |
| libpng | `libpng` | `libpng-dev` | `png` | gnustep-support |
| gmp, nettle | via gnutls | via gnutls | via gnutls | gnustep-support |
| libsndfile | via other packages | `libsndfile1-dev` | via other packages | gnustep-support |
| libao | `libao` | `libao-dev` | `libao` | gnustep-support |
| sqlite | `sqlite` | `libsqlite3-dev` | `sqlite3` | gnustep-support |
| libtiff | `libtiff` | `libtiff5-dev` | `tiff` | gnustep-support |
| GnuTLS | `gnutls` | `libgnutls28-dev` | `gnutls` | gnustep-support |
| cairo | `cairo` | `libcairo2-dev` | `cairo` | gnustep-support |
| flite | `flite` | `flite` | `flite` | gnustep-support |
| FFmpeg | `ffmpeg` | `libav*-dev`, `libsw*-dev` | `ffmpeg` | gnustep-support |
| squashfs-tools-ng | — | `libsquashfs-dev` | `squashfs-tools-ng` | gnustep-support |
| poppler | — | — | — | gnustep-support |
| SANE | `sane` | `libsane-dev` | `sane-backends` | gnustep-support |

The lists also carry things that **aren't** in gnustep-support: lcms2, libxml2, libxslt, libffi, ICU, curl, OpenSSL, CUPS, portaudio, freeglut, libXft, libXt, the xcb utility libraries, D-Bus, Avahi or mDNSResponder, ALSA and xdotool. Where the line falls between "vendor it" and "take it from the OS" is the first open question (see [Idea 1](#idea-1-draw-the-line-what-to-vendor)).

## Ideas

### Idea 1: draw the line (what to vendor)

A possible three-way split:

| Tier | What | Where it comes from |
|---|---|---|
| **OS** | libc, libm, threads, C++ runtime, zlib, xz, zstd, OpenSSL, libusb, PAM, the X client libraries (xcb, libX11 and friends) | The OS, always. They're ABI-stable, security-maintained, and every other program on the machine uses them too. |
| **GNUstep support** | The 16 components above | Vendored, the same version and features on every target. |
| **Candidates** | libxml2, libxslt, libffi, ICU, lcms2, curl, portaudio, libXft | Decide one by one. ICU and libffi are what libs-base builds on, and the versions differ widely between distributions. libxml2, libxslt and curl are in NextBSD's base, so vendoring them on Linux alone is possible. |

Keeping X with the OS on Linux and FreeBSD avoids clashing with the X server and drivers the distribution installs. NextBSD can keep shipping its own X (nextbsd-xlibs, nextbsd-xlibre) as it does now.

### Idea 2: one source repo, many targets

Generalise `build-gnustep-support.sh` (or split it into a target-neutral driver plus per-target files). Keep `sources.lock`, `patches/` and the `build_<name>()` functions shared. Add per-target cross files and sysroots:

| Target | Triple | Sysroot built from |
|---|---|---|
| Debian / Devuan | `x86_64-linux-gnu`, `aarch64-linux-gnu` | `debootstrap --variant=minbase` of the oldest supported release, plus the OS-tier `-dev` packages |
| Arch | `x86_64-pc-linux-gnu` (`aarch64` via Arch Linux ARM) | Possibly the Debian sysroot (see [Idea 4](#idea-4-the-oldest-glibc-wins)), or `pacstrap` |
| FreeBSD | `x86_64-unknown-freebsd`, `aarch64-unknown-freebsd` | `base.txz` of the oldest supported release, plus OS-tier packages |
| NextBSD | as now | The compat base, displayserver-support and xlibs artifacts |

The same pinned toolchain (clang/lld 19.1.7, the nextbsd-toolchain container) can target all of them, because clang is a cross compiler by default. Only the sysroot and the triple change.

### Idea 3: where it installs

The most important decision. NextBSD owns its base system, so gnustep-support installs into `/usr`. On a distribution, `/usr/lib` belongs to the package manager. A vendored `libcairo.so.2` there would overwrite, or be overwritten by, the distribution's.

| Option | How | For | Against |
|---|---|---|---|
| **A. Private prefix beside GNUstep** | For example `/System/Library/Libraries/Support` (Gershwin's layout) or `/opt/gnustep-support`. GNUstep's libraries and apps get a `RUNPATH` (or `$ORIGIN`-relative paths) pointing there. | Never touches `/usr`. Removing it is one directory. Same layout on every OS. | Two copies of cairo, GnuTLS and others can end up **in the same process** if a distribution library pulls in its own (for example a GTK theme engine, or a module loaded by CUPS or SANE). The same soname in one process means one copy wins for everyone. |
| **B. Private prefix + renamed sonames** | As A, but each library gets a Gershwin-specific soname (`libcairo.so.2` → `libgs-cairo.so.2`) and versioned symbols. | Fixes A's same-process clash: both copies can load side by side. | Patches or link tricks for every library; pkg-config files have to say the new names; bigger divergence from upstream. |
| **C. Static, folded into GNUstep** | Build the support libraries as static archives (`-fPIC`) and link them into `libgnustep-base`, `libgnustep-gui`, `libgnustep-back` and `libs-av`, with hidden symbols. | Nothing extra to install, nothing to clash with. | Every library that needs cairo or FFmpeg gets its own copy. Rebuilding for a security fix means rebuilding GNUstep. Apps that link these libraries directly (Player, Preview, Scanner) need them too. |
| **D. `/usr` on NextBSD, A or B elsewhere** | Keep NextBSD as it is. Use a private prefix on the distributions. | NextBSD loses nothing. | Two install layouts to test. |

D (with A to start, and B for the libraries that turn out to clash) looks like the practical path. It's worth measuring before choosing. For example, run Gershwin on Debian with the vendored libraries in a private prefix and check `/proc/<pid>/maps` for two copies of the same library.

### Idea 4: the oldest glibc wins

A binary built against glibc 2.36 runs on 2.36 and newer, never on older. So the Linux builds should use the **oldest glibc of any supported distribution** (today Debian stable / Devuan). Arch, with the newest glibc, then runs the same binaries.

That suggests **one Linux build per architecture** for Debian, Devuan and Arch together. The libraries would be identical, and only the install packaging (Idea 6) would differ. To verify it, run the stage checks' `DT_NEEDED` scan with a symbol-version check that lists every `GLIBC_2.x` a library requires.

The same applies to FreeBSD: build against the oldest supported release. FreeBSD keeps old symbol versions working on newer releases.

C++ (poppler) needs care. NextBSD and FreeBSD use libc++, the Linux distributions libstdc++. Either build poppler against the distribution's libstdc++ from the sysroot, or link libc++ statically into poppler.

### Idea 5: features that have to differ

"The same features everywhere" doesn't fully work, because some of the choices are about the OS's hardware interfaces:

| Component | NextBSD / FreeBSD | Linux |
|---|---|---|
| libao, flite | OSS (`/dev/dsp`) | OSS isn't usually there. ALSA (or PipeWire's ALSA plugin), which means ALSA's library from the OS tier. |
| FFmpeg input device | `oss` | `alsa` (plus `xcbgrab` or a pipe for screen capture) |
| SANE | libusb + CAM | libusb + Linux SCSI generic (`sg`) |

Everything else (codecs, formats, cairo surfaces, no D-Bus/Avahi/GLib) can stay the same.

Keep the differences in one table per target in the repo, and have the stage checks assert them, as `build_ffmpeg` already does for its configure output.

### Idea 6: how it reaches the machine

The build output is a staged directory tree per target and architecture. The ways to deliver it, from simplest:

1. **A tarball, unpacked by gershwin-developer** before GNUstep builds, like a toolchain SDK. The `OSSupport/<os>.txt` lists then shrink to the OS tier and the build tools.
2. **Native packages generated from the same tree.** One staged directory wrapped as:
   - a `.deb` (`dpkg-deb --build`, for Debian and Devuan);
   - an Arch package (a `PKGBUILD` whose `package()` just copies the tree);
   - a FreeBSD or NextBSD package (`pkg create` with a manifest).

   They'd all be built from the same files, so they're identical inside. The package manager then knows about the files, so upgrades and removal work.
3. **Part of a Gershwin package.** If Gershwin itself becomes a package on these systems, the support libraries go in it (or in a dependency).

2 seems the best fit. It keeps the package managers honest, and the live ISOs (gershwin-desktop's targets) install one package instead of dozens.

### Idea 7: CI and checks

- **One matrix job per target and architecture:** `{linux-gnu, freebsd, nextbsd} × {amd64, arm64}`. That's six builds instead of one per distribution, if Idea 4 holds.
- Every job runs in the pinned toolchain container, with its sysroot cached by a hash of the sysroot recipe.
- Today's stage checks work per target as they are: soname, allowed `DT_NEEDED` list (per target), no RPATH, no build-host paths, nothing over an OS file. Add:
  - the highest `GLIBC_2.x` symbol version (Linux);
  - the `RUNPATH` from Idea 3, if used;
  - a **coexistence test**: on each distribution, install the distribution's own cairo, GnuTLS and FFmpeg, then load GNUstep and confirm the vendored copies are the ones in use.
- The existing boot + login + screenshot gate in gershwin-desktop then tests the result end to end on each distribution's live ISO.

### Idea 8: keeping it current

Using distribution packages brings security updates for free. Vendoring means doing that ourselves:

- Watch upstream releases and advisories for the components most exposed to untrusted input: GnuTLS, FFmpeg, poppler, libtiff, giflib, libpng, sqlite.
- Bumping a version is a one-line change to `sources.lock` plus the hash. The checks and the boot gate do the rest.
- With one Linux build (Idea 4), a fix ships to Debian, Devuan and Arch at once.

## Open questions

- **Where's the line?** ICU, libffi and libxml2/libxslt: vendor them (same Foundation everywhere) or not (smaller, and the OS keeps them patched)?
- **Private prefix (A) or renamed sonames (B)?** Depends on how often two copies really meet in one process. Needs measuring.
- **One Linux build or one per distribution?** One works if the oldest-glibc build runs everywhere, and if the audio and SANE differences are the same on all three.
- **Native packages or a tarball?** And if native, which repository hosts them for each distribution?
- **Does gnustep-support stay one repo** with a target matrix, or become a shared core plus thin per-OS repos (as NextBSD splits displayserver-support, xlibs and gnustep-support)?

## A possible first experiment

1. Debian stable, amd64 only, Idea 3 option A (private prefix).
2. Cross-build three components that GNUstep uses directly and that Debian also ships: **libpng, cairo, GnuTLS**.
3. Build libs-base, libs-gui and libs-back against them, with `RUNPATH` set to the prefix.
4. Run Gershwin on a Debian VM with Debian's own cairo and GnuTLS also installed. Check which copies are loaded (`/proc/<pid>/maps`), and whether anything loads both.
5. If it holds up, add FFmpeg (the biggest version differences between distributions), then repeat on Arch with the same binaries to test Idea 4.
