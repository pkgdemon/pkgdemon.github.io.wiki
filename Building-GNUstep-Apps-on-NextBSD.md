# Building GNUstep apps on NextBSD

Part two of [Building GNUstep core libraries on NextBSD](Building-GNUstep--Core-Libraries-on-NextBSD). Finish that guide first, including its Fonts section. Apps won't display properly without a font.

This guide builds apps as a normal user and installs them into `~/Applications`. Root isn't needed.

| App | Repository | Workaround |
|---|---|---|
| Terminal | [nu-gap/apps-terminal](https://github.com/nu-gap/apps-terminal) | None |
| FileViewer | [nu-gap/Finder](https://github.com/nu-gap/Finder) | Patch |
| InnerSpace | [nu-gap/apps-innerspace](https://github.com/nu-gap/apps-innerspace) | Makefile edit |
| WindowManager | [pkgdemon/gnustep-windowmanager](https://github.com/pkgdemon/gnustep-windowmanager) | Fixed in this fork |
| Dock | [gnustep/apps-dock](https://github.com/gnustep/apps-dock) | Patch |

## Requirements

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
git clone https://github.com/nu-gap/Finder.git
git clone https://github.com/nu-gap/apps-innerspace.git
git clone https://github.com/pkgdemon/gnustep-windowmanager.git
git clone https://github.com/gnustep/apps-dock.git
```

## Build each app

### Terminal

No changes needed.

```sh
cd ~/apps-terminal
gmake install
```

### FileViewer

FileViewer uses `libmount`, which only exists on Linux. The patch finds network mounts with `getmntinfo` instead and only links `-lmount` on Linux. It was made against commit `fdea6a7`.

Create the patch file:

```sh
cat > /tmp/finder-bsd.patch <<'EOF'
diff --git a/FVModel.m b/FVModel.m
index 1d111a3..a1158dd 100644
--- a/FVModel.m
+++ b/FVModel.m
@@ -20,7 +20,13 @@
 #define _GNU_SOURCE 1
 #import "FVModel.h"
 #include <sys/stat.h>
+#ifdef __linux__
 #include <libmount/libmount.h>
+#else
+#include <sys/param.h>
+#include <sys/ucred.h>
+#include <sys/mount.h>
+#endif
 #include <dirent.h>
 #include <errno.h>
 #include <fcntl.h>
@@ -54,6 +60,7 @@ + (NSArray *)networkPaths
 + (NSArray *)networkPathsFromMountTable:(NSString *)filename
 {
   NSMutableSet *paths = [NSMutableSet set];
+#ifdef __linux__
   struct libmnt_table *table = mnt_new_table ();
   struct libmnt_iter *iterator = mnt_new_iter (MNT_ITER_BACKWARD);
   if (table && iterator
@@ -86,6 +93,16 @@ + (NSArray *)networkPathsFromMountTable:(NSString *)filename
     }
   mnt_free_iter (iterator);
   mnt_free_table (table);
+#else
+  /* BSD has no mount table file to parse, so filename is ignored here. */
+  struct statfs *mounts;
+  int count = getmntinfo (&mounts, MNT_NOWAIT);
+  for (int i = 0; i < count; i++)
+    if (!(mounts[i].f_flags & MNT_LOCAL))
+      [paths addObject:[[NSFileManager defaultManager]
+                           stringWithFileSystemRepresentation:mounts[i].f_mntonname
+                                                       length:strlen (mounts[i].f_mntonname)]];
+#endif
   return [[paths allObjects] sortedArrayUsingSelector:@selector (compare:)];
 }
 
diff --git a/GNUmakefile b/GNUmakefile
index b1927f9..a79e852 100644
--- a/GNUmakefile
+++ b/GNUmakefile
@@ -8,5 +8,8 @@ FileViewer_HEADER_FILES = FVDesktop.h FVDesktopLayout.h FVApplication.h FVWindow
 FileViewer_RESOURCE_FILES = Resources/FileViewer.png Resources/HardDisk.tiff
 FileViewer_APPLICATION_ICON = FileViewer.png
 FileViewer_OBJCFLAGS = -Wall -Wextra -Wno-unused-parameter
-ADDITIONAL_GUI_LIBS += -lmount -lX11 -lXext
+ADDITIONAL_GUI_LIBS += -lX11 -lXext
+ifneq (,$(findstring linux,$(GNUSTEP_TARGET_OS)))
+ADDITIONAL_GUI_LIBS += -lmount
+endif
 include $(GNUSTEP_MAKEFILES)/application.make
EOF
```

Apply it and install:

```sh
cd ~/Finder
git apply /tmp/finder-bsd.patch
gmake install
```

Known limitations:

- `FVOperations.m` copies and recursively deletes folders through `/proc/self/fd/...`, and NextBSD has no `/proc`. Expect those two operations to fail.
- `dev` and `fd` appear under Network in the sidebar, because those system filesystems aren't flagged as local.

### InnerSpace

The `Space2View` and `SporView` modules hardcode the `LOCAL` install domain, so a normal install fails with `mkdir: /Local/Library/Bundles: Permission denied`. They don't need a separate install, because the modules are already copied into `InnerSpace.app/Resources`. Every other module turns its separate install off, so do the same for these two:

```sh
cd ~/apps-innerspace
for m in Space2View SporView; do
  f=$m.bproj/GNUmakefile
  awk -v m=$m '{print} /^BUNDLE_EXTENSION/{print m "_STANDARD_INSTALL = no"}' $f > $f.new
  cat $f.new > $f
  rm $f.new
done
gmake install
```

InnerSpace also loads modules from `~/Library/InnerSpace`, but not from `~/Library/Bundles`. To keep a copy of these two modules in your user Library, which is optional:

```sh
mkdir -p ~/Library/InnerSpace
cp -R Space2View.bproj/Space2View.InnerSpace ~/Library/InnerSpace/
cp -R SporView.bproj/SporView.InnerSpace ~/Library/InnerSpace/
```

Known limitation: without a window manager, InnerSpace covers the whole screen and ignores the keyboard and mouse. To stop it, run `pkill -x InnerSpace` from another session.

### WindowManager

Use the fork in the clone step above, not upstream. It has two fixes:

- It installs to `~/Applications` instead of the hardcoded `/System/Library/CoreServices/Applications`.
- It doesn't register its X connection in `NSRunLoopCommonModes`, which crashes at startup on libs-base after commit `a695ce95b`.

```sh
cd ~/gnustep-windowmanager
gmake
gmake install
```

### Dock

The Dock includes `mntent.h`, which only exists on Linux. The patch adds `DockMntent.h`, which provides the same mount-listing functions using `getmntinfo`. It also reports NextBSD's `linprocfs` as type `proc`, so the Dock reads running apps from `/compat/linux/proc`. Linux builds still use the real `mntent.h`. It was made against commit `1fb99ab`.

Create the patch file:

```sh
cat > /tmp/dock-bsd.patch <<'EOF'
diff --git a/DockMntent.h b/DockMntent.h
new file mode 100644
index 0000000..4b6e9a0
--- /dev/null
+++ b/DockMntent.h
@@ -0,0 +1,69 @@
+/* setmntent/getmntent for systems without <mntent.h>, built on getmntinfo. */
+#ifndef DOCK_MNTENT_H
+#define DOCK_MNTENT_H
+
+#ifdef __linux__
+#include <mntent.h>
+#else
+#include <stdio.h>
+#include <string.h>
+#include <sys/param.h>
+#include <sys/ucred.h>
+#include <sys/mount.h>
+
+#ifndef _PATH_MOUNTED
+#define _PATH_MOUNTED "/etc/mtab"
+#endif
+
+struct mntent
+{
+  char *mnt_fsname;
+  char *mnt_dir;
+  char *mnt_type;
+  char *mnt_opts;
+};
+
+static struct statfs *dock_mounts;
+static int dock_mount_count;
+static int dock_mount_index;
+
+static inline FILE *
+setmntent(const char *filename, const char *type)
+{
+  (void)filename;
+  (void)type;
+  dock_mount_count = getmntinfo(&dock_mounts, MNT_NOWAIT);
+  dock_mount_index = 0;
+  return dock_mount_count > 0 ? (FILE *)dock_mounts : NULL;
+}
+
+static inline struct mntent *
+getmntent(FILE *stream)
+{
+  static struct mntent entry;
+  struct statfs *fs;
+
+  (void)stream;
+  if (dock_mount_index >= dock_mount_count)
+    {
+      return NULL;
+    }
+  fs = &dock_mounts[dock_mount_index++];
+  entry.mnt_fsname = fs->f_mntfromname;
+  entry.mnt_dir = fs->f_mntonname;
+  /* Callers look for type "proc" to find the Linux-style process tree. */
+  entry.mnt_type = strcmp(fs->f_fstypename, "linprocfs") == 0
+    ? "proc" : fs->f_fstypename;
+  entry.mnt_opts = "";
+  return &entry;
+}
+
+static inline int
+endmntent(FILE *stream)
+{
+  (void)stream;
+  return 1;
+}
+#endif
+
+#endif
diff --git a/RecyclerController.m b/RecyclerController.m
index d5891bd..5b11d77 100644
--- a/RecyclerController.m
+++ b/RecyclerController.m
@@ -11,7 +11,7 @@
 
 #import "RecyclerController.h"
 #import <dirent.h>
-#import <mntent.h>
+#import "DockMntent.h"
 #import <paths.h>
 #import <string.h>
 
diff --git a/RunningApplicationScanner.m b/RunningApplicationScanner.m
index c31bd30..9d60ff4 100644
--- a/RunningApplicationScanner.m
+++ b/RunningApplicationScanner.m
@@ -13,7 +13,7 @@
 #import "DockItem.h"
 #import <ctype.h>
 #import <limits.h>
-#import <mntent.h>
+#import "DockMntent.h"
 #import <paths.h>
 #import <stdlib.h>
 #import <string.h>
diff --git a/X11DockManager.m b/X11DockManager.m
index c2cbd92..d2d61b5 100644
--- a/X11DockManager.m
+++ b/X11DockManager.m
@@ -26,7 +26,7 @@
 #import <X11/Xutil.h>
 #import <X11/extensions/shape.h>
 #import <limits.h>
-#import <mntent.h>
+#import "DockMntent.h"
 #import <paths.h>
 #import <stdlib.h>
 #import <string.h>
diff --git a/X11DockManagerPrivate.h b/X11DockManagerPrivate.h
index 82891d0..7434dfb 100644
--- a/X11DockManagerPrivate.h
+++ b/X11DockManagerPrivate.h
@@ -26,7 +26,7 @@
 #import <X11/Xutil.h>
 #import <X11/extensions/shape.h>
 #import <limits.h>
-#import <mntent.h>
+#import "DockMntent.h"
 #import <paths.h>
 #import <stdlib.h>
 #import <string.h>
EOF
```

Apply it and install:

```sh
cd ~/apps-dock
git apply /tmp/dock-bsd.patch
gmake install
```

The app installs as `DockWM.app`.
