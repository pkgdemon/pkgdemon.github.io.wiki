# Building GNUstep apps on NextBSD

This guide builds apps as a normal user and installs them into `~/Applications`. Root isn't needed.

| App | Repository | NextBSD changes in the fork |
|---|---|---|
| Terminal | [nu-gap/apps-terminal](https://github.com/nu-gap/apps-terminal) | None needed |
| FileViewer | [pkgdemon/Finder](https://github.com/pkgdemon/Finder) | Uses `getmntinfo` instead of Linux's `libmount`, hides system filesystems from Network |
| InnerSpace | [pkgdemon/apps-innerspace](https://github.com/pkgdemon/apps-innerspace) | Skips the separate root-only install of two modules |
| WindowManager | [pkgdemon/gnustep-windowmanager](https://github.com/pkgdemon/gnustep-windowmanager) | Installs to `~/Applications`, avoids a libs-base crash |
| Dock | [pkgdemon/apps-dock](https://github.com/pkgdemon/apps-dock) | Replaces Linux's `mntent.h`, reads running apps from `/compat/linux/proc` |

## Requirements

### Core libraries

Complete [Building GNUstep core libraries on NextBSD](Building-GNUstep--Core-Libraries-on-NextBSD) first, including its Fonts section. Apps won't display properly without a font.

### `~/.zprofile`

```sh
source /System/Library/Makefiles/GNUstep.sh
export LIBRARY_PATH=/usr/X11/lib:/Developer/Link
export CPATH=/usr/X11/include
export GNUSTEP_INSTALLATION_DOMAIN="USER"
```

Log in again after creating it.

- **`GNUstep.sh`**: sets up the GNUstep paths and tools.
- **`LIBRARY_PATH`**: lets the linker find X11 and the `-lBlocksRuntime` and `-ldispatch` symlinks in `/Developer/Link`.
- **`CPATH`**: for apps that include X11 headers directly.
- **`GNUSTEP_INSTALLATION_DOMAIN`**: installs apps into `~/Applications`.

### `~/.xinitrc`

This starts WindowManager, the Dock and FileViewer with `startx`, and ends the session when FileViewer quits:

```sh
. /System/Library/Makefiles/GNUstep.sh

openapp WindowManager.app &
WM_PID=$!
sleep 1

openapp DockWM.app &
DOCK_PID=$!
sleep 1

openapp FileViewer.app

kill $DOCK_PID $WM_PID
```

FileViewer runs in the foreground, so quitting it moves on to the `kill` line, and X exits when the script ends.

## Clone the apps

```sh
cd ~
git clone https://github.com/nu-gap/apps-terminal.git
git clone https://github.com/pkgdemon/Finder.git
git clone https://github.com/pkgdemon/apps-innerspace.git
git clone https://github.com/pkgdemon/gnustep-windowmanager.git
git clone https://github.com/pkgdemon/apps-dock.git
```

## Build each app

### Terminal

```sh
cd ~/apps-terminal
gmake install
```

### FileViewer

```sh
cd ~/Finder
gmake install
```

Known limitation: `FVOperations.m` copies and recursively deletes folders through `/proc/self/fd/...`, and NextBSD has no `/proc`. Expect those two operations to fail.

### InnerSpace

```sh
cd ~/apps-innerspace
gmake install
```

InnerSpace also loads modules from `~/Library/InnerSpace`, but not from `~/Library/Bundles`. To keep a copy of `Space2View` and `SporView` in your user Library, which is optional:

```sh
mkdir -p ~/Library/InnerSpace
cp -R Space2View.bproj/Space2View.InnerSpace ~/Library/InnerSpace/
cp -R SporView.bproj/SporView.InnerSpace ~/Library/InnerSpace/
```

Known limitation: without a window manager, InnerSpace covers the whole screen and ignores the keyboard and mouse. To stop it, run `pkill -x InnerSpace` from another session.

### WindowManager

```sh
cd ~/gnustep-windowmanager
gmake
gmake install
```

### Dock

```sh
cd ~/apps-dock
gmake install
```

The app installs as `DockWM.app`.
