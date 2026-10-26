# Details

**Download the ISO:** [gershwin-on-nextbsd-dev (NextBSD packages only, 899 MB)](https://github.com/pkgdemon/gershwin-desktop/releases/tag/nextbsd-dev)


> ## 52% smaller: 1.84 GB → 899 MB
> Same Gershwin desktop, same boot and login test, built from NextBSD packages instead of FreeBSD ports. That's with the full compiler toolchain still on the ISO.
>
> **Why NextBSD's packaging is smaller:**
> - **Built for the job.** Each library is built once, from pinned source, with only the features the desktop uses. FreeBSD ports enable every option and pull in whatever those options depend on.
> - **No duplicate stacks.** One X, one Mesa and one set of graphics libraries, shared by everything. Ports bring their own copies, and their dependency chains: shared LLVM, Python, Perl, GTK-era libraries.
> - **No unneeded daemons.** No D-Bus or Avahi. NextBSD uses launchd, Distributed Objects and mDNSResponder, which are already in the base system.
> - **Optional means optional.** X, Mesa, GNUstep support and the toolchain are separate packages, and each pulls in only what it needs.


The Gershwin-on-NextBSD live ISO used to install Gershwin's build and runtime dependencies from **FreeBSD ports**. That was 55 packages in gershwin-developer's `Library/OSSupport/nextbsd.txt`, plus FreeBSD's XLibre, Mesa and tools from gershwin-desktop's `targets/nextbsd/pkglist.txt`, together with every dependency those pulled in. It now installs **only NextBSD packages**: the base system plus NextBSD's optional base packages. No FreeBSD repository is configured or used during the build, and nothing from FreeBSD ports ends up on the ISO.

## Size: before and after (amd64)

Sizes are in GitHub's units (1 GB = 1024³ bytes), so they match the release pages; exact byte counts are given too.

| ISO | Size | Packaging |
|---|--:|---|
| gershwin-on-nextbsd **rc** (2026-10-20) | **1.82 GB** (1,955,536,896 bytes) | FreeBSD ports |
| gershwin-on-nextbsd **dev** (2026-10-18) | **1.84 GB** (1,977,223,168 bytes) | FreeBSD ports |
| gershwin-on-freebsd **dev** (2026-10-25), for reference | 1.79 GB (1,917,620,224 bytes) | FreeBSD |
| **gershwin-on-nextbsd, NextBSD packages only** (2026-10-26, [run 40271482525](https://github.com/pkgdemon/gershwin-desktop/actions/runs/40271482525)) | **899 MB** (942,620,672 bytes) | NextBSD packages |

**About 52% smaller** than the current NextBSD ISO. That's with the full on-machine toolchain (clang, gmake, git, CMake and autotools) still installed, which was deliberate for this first run.

The build passed, and so did the boot, login and screenshot test.

Inside the new ISO, the root filesystem is 2.6 GB uncompressed and 830 MB compressed (`rootfs.uzip`).

### Where the space goes now

From the build's size report, installed sizes:

| What | Size | Notes |
|---|--:|---|
| NextBSD-kernel-extensions | 963 MiB | Mostly the NVIDIA bundle and GPU firmware. The biggest item. |
| `/Developer` | 348 MiB | Gershwin's source checkouts, left after the build. Not used at runtime. |
| NextBSD-freebsd-compat | 339 MiB | The base system: libc, PAM and the commands. |
| NextBSD-toolchain | 287 MiB | Kept on purpose for this run. |
| Gershwin's `/System` trees | about 270 MiB | The apps and frameworks themselves. |
| NextBSD-mesa | 94 MiB | OpenGL, EGL and GBM, X-free. |
| NextBSD-userland | 79 MiB | The Darwin/Mach userland. |
| NextBSD-kernel | 30 MiB | |
| NextBSD-gnustep-support | 30 MiB | Image formats, GnuTLS, cairo, sound, SQLite, FFmpeg and flite. |
| NextBSD-xlibre | 23 MiB | The X server, drivers, xterm, twm, xclock and the core fonts. |
| pkg | 18 MiB | |
| NextBSD-xlibs | 15 MiB | The X client libraries. |
| NextBSD-printing-support | 13 MiB | Apple's CUPS. |
| NextBSD-contrib | 12 MiB | sudo, zsh and pico. |
| NextBSD-displayserver-support | 11 MiB | Libraries shared by display servers. |
| NextBSD-mesa-x11 | 2 MiB | GLX and Mesa's X11 EGL. |

The whole X and GNUstep library stack (xlibs, mesa, mesa-x11, xlibre, gnustep-support, displayserver-support) is about **186 MiB**. FreeBSD's ports pulled in far more for the same job: LLVM shared libraries, Python, Perl, GTK-era libraries, D-Bus, Avahi and their dependency chains.

### Further cuts, not done yet

- **Delete `/Developer` after the build:** saves about 350 MiB.
- **Remove NextBSD-toolchain after the build:** saves about 290 MiB. Gershwin is already compiled, and `pkg install NextBSD-toolchain` brings it back for anyone who wants to rebuild.
- **Split NVIDIA out of NextBSD-kernel-extensions:** most of its 963 MiB. That's the planned E21 kext split.

With the first two alone, the ISO would probably be around 650–700 MB.

## D-Bus: really used by some components, so it should be optional

D-Bus **is** used by parts of Gershwin. Those parts need it for real, so it isn't dead weight. But only those parts need it, and they were all built so that D-Bus was **required** for the whole desktop to build. Now D-Bus is **optional**: when it's installed, these features are built exactly as before; when it isn't, they're turned off and everything else still builds and runs.

| Component | What D-Bus is used for | Without D-Bus |
|---|---|---|
| **Menu** | The global-menu importers for non-GNUstep apps: `com.canonical.dbusmenu` and `org.gtk.Menus` (Electron, Chromium and other libdbusmenu programs), plus MPRIS media-player control | GNUstep apps (Distributed Objects) and GTK/Qt apps through the toolkit modules still get global menus. Electron/Chromium menus and MPRIS controls are unavailable. This is the same path Menu already took when a session had no bus. |
| **Keychain** | It *is* a D-Bus service (`org.freedesktop.secrets`, the Secret Service) | Not built. Without a bus it would have no clients anyway. |
| **Workspace** | Optional already: `org.freedesktop.FileManager1`, and Unity launcher badges for non-GNUstep apps | Built with `--disable-dbus` on NextBSD. |
| **Gershwin.sh** (session start) | Started a session bus with `dbus-launch` whenever Menu was installed | Only runs `dbus-launch` if it exists. |

NextBSD's direction is Darwin's: GNUstep Distributed Objects, XPC, launchd and notifyd, not D-Bus. So on NextBSD these components build without D-Bus. Systems that do ship D-Bus (Linux, FreeBSD) keep these features unchanged.

The same "optional when the library isn't there" rule was applied to:
- **lcms2:** ColorAssistant and the Color pane are skipped.
- **ALSA:** networkmidid builds with its existing "no MIDI port layer" path.
- **libintl:** Menu's GTK key names are in English only.

## The PRs, and why each is needed

All of these are against the `dev` branch of the pkgdemon forks.

### Gershwin side

| PR | Why it's needed |
|---|---|
| [gershwin-developer#1](https://github.com/pkgdemon/gershwin-developer/pull/1) — install only NextBSD packages | `nextbsd.txt` drops the 55 FreeBSD ports for six NextBSD packages, installed from the NextBSD repository. On NextBSD only, the build also: looks in `/usr/X11`, where NextBSD keeps X and cairo; builds Workspace with `--disable-dbus`; and checks out gershwin-components from the pkgdemon fork. |
| [gershwin-components#1](https://github.com/pkgdemon/gershwin-components/pull/1) — build without D-Bus, libintl, lcms2 and ALSA; find X in `/usr/X11` | Before, each of those libraries being missing failed the whole `make install`. Each is now optional, as described above. It also makes LoginWindow and the Keyboard, Mouse and Energy panes find `X`, `setxkbmap`, `xkbcomp`, `xinput` and `xset` in `/usr/X11/bin`. Without that, the greeter couldn't start X on NextBSD. |
| [gershwin-terminal#1](https://github.com/pkgdemon/gershwin-terminal/pull/1) — link `-liconv` only when a separate libiconv exists | Terminal linked `-liconv` on every FreeBSD-type system. NextBSD has iconv in libc and no separate `libiconv.so`, so the link failed and stopped the build. FreeBSD and OpenBSD are unchanged. |
| [gershwin-system#1](https://github.com/pkgdemon/gershwin-system/pull/1) — run without D-Bus, and find X in `/usr/X11` | Guards `dbus-launch` at login. Adds `/usr/X11/bin` to the session's and LoginWindow's `PATH`, since launchd jobs don't have it, so the session finds `xset`, `setxkbmap`, `xinput` and `xrandr`. Stops `SystemPrepare.sh` on NextBSD, where it would otherwise configure FreeBSD's repository and install Xorg and D-Bus. |
| [gershwin-developer#2](https://github.com/pkgdemon/gershwin-developer/pull/2) — check out terminal and system from the forks | So the build uses the two fixes above. |
| [gershwin-developer#3](https://github.com/pkgdemon/gershwin-developer/pull/3) — configure libs-gui with ICU's cflags | NextBSD's ICU is Apple's single `libicucore`, with headers in `/usr/include/icucore`. libs-gui's configure found `icu-i18n.pc` but checked the headers without its cflags, then fell back to `-licui18n -licuuc -licudata`, which don't exist on NextBSD, so `libgnustep-gui` failed to link. Passing pkg-config's cflags makes it link `libicucore`. |
| [gershwin-desktop#1](https://github.com/pkgdemon/gershwin-desktop/pull/1) — build the live ISO from NextBSD packages only (open; this is the CI gate) | Doesn't configure or ship a FreeBSD repository. Uses NextBSD's own pkg and its `/private/etc` config. Installs NextBSD-toolchain, which brings git, before cloning Gershwin. `pkglist.txt` becomes `NextBSD-xlibre` in place of FreeBSD's XLibre, Mesa and X tools. Removes the D-Bus and ALSA LaunchDaemons and the D-Bus check. Fails the build if any non-NextBSD package gets installed. Points at the `nextbsd` org and the pkgdemon gershwin-developer fork. Prints the size report above. |

### NextBSD side: the packaging this builds on

| Change | Why it matters here |
|---|---|
| NextBSD's own pkg 2.8.4, and the optional base packages ([nextbsd-pkg#28](https://github.com/nextbsd/nextbsd-pkg/pull/28)) | `pkg install NextBSD-xlibre`, `NextBSD-gnustep-support`, `NextBSD-toolchain` and so on replace the FreeBSD ports. |
| xterm, twm, xclock, the core fonts, setuid Xorg, `.local` name resolution ([nextbsd-xlibre#19](https://github.com/nextbsd/nextbsd-xlibre/pull/19), [#21](https://github.com/nextbsd/nextbsd-xlibre/pull/21), [#23](https://github.com/nextbsd/nextbsd-xlibre/pull/23)–[#27](https://github.com/nextbsd/nextbsd-xlibre/pull/27), [#29](https://github.com/nextbsd/nextbsd-xlibre/pull/29), [nextbsd-userland#462](https://github.com/nextbsd/nextbsd-userland/pull/462)) | `startx` works out of the box. A normal user can start X. xauth's hostname lookup works. |
| Mesa split into an X-free core and `NextBSD-mesa-x11` ([nextbsd-mesa#11](https://github.com/nextbsd/nextbsd-mesa/pull/11), [nextbsd-pkg#35](https://github.com/nextbsd/nextbsd-pkg/pull/35)) | Mesa without X for a future display server; X installs pull in the 2 MB mesa-x11. |
| Intel iris/crocus in Mesa ([nextbsd-mesa#8](https://github.com/nextbsd/nextbsd-mesa/pull/8)) | Hardware OpenGL on Intel. |

## Still missing on NextBSD

These tools aren't shipped by NextBSD, so the features that use them don't work yet:

| Tool | Feature |
|---|---|
| `xbacklight` | Backlight control (Energy pane, System Profiler) |
| `xmodmap` | Key remapping (Keyboard pane) |
| `xcalib` | Colour calibration (Color pane) |
| `xdotool` | Whisper typing |

Also:
- **AppImage mounting** needs squashfs and fuse, which aren't shipped.
- **gershwin-nested-session** needs a nested X server (Xephyr or Xnest), which NextBSD-xlibre doesn't build.
