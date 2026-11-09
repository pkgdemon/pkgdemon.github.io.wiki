# Main queue wakeups on NextBSD

Part of [Building GNUstep core libraries on NextBSD](Building-GNUstep--Core-Libraries-on-NextBSD).

This page explains a suspected bug, how to test for it on a stock GNUstep build, and what I think the fix is. **The diagnosis so far comes from reading the code. Nobody has run it yet**, so treat it as a theory until the test below says otherwise.

## The suspected problem

GNUstep's run loop is supposed to wake up when something is sent to the main queue with `dispatch_async(dispatch_get_main_queue(), ...)`. On NextBSD with unmodified libs-base, I expect that wakeup to be missed.

| Step | Where | What happens |
|---|---|---|
| 1 | libdispatch `src/queue.c`, `_dispatch_runloop_queue_handle_init` | On NextBSD and FreeBSD, the main queue's wakeup is a pipe. The handle packs both ends into one value: `(readfd << 32) \| writefd`. |
| 2 | libdispatch `_dispatch_get_main_queue_handle_4CF` | Returns that packed value. |
| 3 | libs-base `Source/NSRunLoop.m`, `GSPrivateDispatchHandle` | Keeps the value as a pointer. |
| 4 | libs-base `Source/unix/GSRunLoopCtxt.m` | Casts it with `(int)(intptr_t)` and polls it for input. That keeps the low 32 bits, which is the **write** end. |
| 5 | libdispatch `_dispatch_runloop_queue_class_poke` | Writes the wakeup byte to the pipe, so it shows up on the **read** end, which nothing is polling. |

There's a second half. Even if the run loop did watch the read end, nothing would read the byte out of the pipe. libs-base only clears its wakeup on Linux, and `_dispatch_main_queue_callback_4CF` doesn't read it. The run loop would then fire over and over.

Mach isn't the cause. NextBSD's libdispatch has Mach enabled, but its run loop handle is still the pipe pair, and stock upstream libdispatch packs it the same way.

## Before testing

Build the libraries from the [guide](Building-GNUstep--Core-Libraries-on-NextBSD), then in the same shell, or a new one with step 3 repeated:

```sh
. /System/Library/Makefiles/GNUstep.sh
```

Check that libs-base was built with the run loop integration at all, and that the symbols exist:

```sh
grep GS_USE_LIBDISPATCH_RUNLOOP /System/Library/Headers/GNUstepBase/GSConfig.h
nm -D /usr/lib/system/libsystem_dispatch.so | grep -E '_dispatch_(get_main_queue_(handle|port)|main_queue_callback)_4CF'
```

The first line should define it as `1`. If it's `0`, libs-base's configure didn't detect libdispatch's functions, and that is the first thing to fix, because the rest of this page doesn't apply until it is. Look in `$SOURCES/libs-base/config.log` for `_dispatch_get_main_queue_handle_4CF` to see why.

## The test program

Save this as `mainq.m`:

```objc
#import <Foundation/Foundation.h>
#include <dispatch/dispatch.h>
#include <errno.h>
#include <fcntl.h>
#include <poll.h>
#include <stdint.h>
#include <stdio.h>
#include <string.h>
#include <sys/resource.h>
#include <time.h>
#include <unistd.h>

/* Private libdispatch call. On NextBSD the handle is 64 bits wide. */
extern uint64_t _dispatch_get_main_queue_handle_4CF(void);

static double ran_after = -1;
static double sent_at;

static double now(void)
{
    struct timespec ts;

    clock_gettime(CLOCK_MONOTONIC, &ts);
    return ts.tv_sec + ts.tv_nsec / 1e9;
}

static double cpu_seconds(void)
{
    struct rusage ru;

    getrusage(RUSAGE_SELF, &ru);
    return ru.ru_utime.tv_sec + ru.ru_utime.tv_usec / 1e6 +
        ru.ru_stime.tv_sec + ru.ru_stime.tv_usec / 1e6;
}

static const char *access_mode(int fd)
{
    int flags = fcntl(fd, F_GETFL);

    if (flags == -1)
        return strerror(errno);
    switch (flags & O_ACCMODE) {
    case O_RDONLY: return "read end";
    case O_WRONLY: return "write end";
    default:       return "read/write";
    }
}

static int readable(int fd, int ms)
{
    struct pollfd p = { .fd = fd, .events = POLLIN };

    return poll(&p, 1, ms) > 0 && (p.revents & POLLIN);
}

/* Does the wakeup reach the descriptors, with no run loop involved? */
static int probe(void)
{
    uint64_t h = _dispatch_get_main_queue_handle_4CF();
    int high = (int)(h >> 32);
    int low = (int)(h & 0xffffffff);

    printf("handle = 0x%016llx  high = %d  low = %d\n",
        (unsigned long long)h, high, low);
    if (high != 0)
        printf("high: %s, low: %s\n", access_mode(high), access_mode(low));
    else
        printf("single descriptor: %s\n", access_mode(low));

    dispatch_async(dispatch_get_main_queue(), ^{ });

    if (high != 0)
        printf("readable after dispatch_async: high = %d, low = %d\n",
            readable(high, 2000), readable(low, 0));
    else
        printf("readable after dispatch_async: %d\n", readable(low, 2000));
    return 0;
}

/* Does NSRunLoop actually run a block sent to the main queue? */
static int runloop(void)
{
    double start_cpu, used;

    /* Without a timer the run loop has no reason to wait. It is far enough
     * away that it can't be what wakes the loop during the test. */
    [NSTimer scheduledTimerWithTimeInterval: 3600.0
                                     target: [NSDate class]
                                   selector: @selector(date)
                                   userInfo: nil
                                    repeats: NO];

    dispatch_async(dispatch_get_global_queue(0, 0), ^{
        sleep(1);
        sent_at = now();
        dispatch_async(dispatch_get_main_queue(), ^{
            ran_after = now() - sent_at;
        });
    });

    start_cpu = cpu_seconds();
    [[NSRunLoop currentRunLoop] runUntilDate:
        [NSDate dateWithTimeIntervalSinceNow: 6.0]];
    used = cpu_seconds() - start_cpu;

    printf("cpu used in 6 s: %.2f s\n", used);
    if (ran_after < 0) {
        printf("FAIL: the main queue block never ran\n");
        return 1;
    }
    printf("block ran after %.4f s\n", ran_after);
    if (used > 1.0) {
        printf("FAIL: block ran, but the run loop is spinning\n");
        return 2;
    }
    printf("PASS\n");
    return 0;
}

int main(int argc, char **argv)
{
    int rc;

    @autoreleasepool {
        if (argc == 2 && strcmp(argv[1], "probe") == 0)
            rc = probe();
        else if (argc == 2 && strcmp(argv[1], "runloop") == 0)
            rc = runloop();
        else {
            fprintf(stderr, "usage: %s probe|runloop\n", argv[0]);
            rc = 64;
        }
    }
    return rc;
}
```

Build it and run each mode as a separate process, because `probe` leaves a byte in the pipe:

```sh
clang -fblocks $(gnustep-config --objc-flags) mainq.m -o mainq \
    $(gnustep-config --base-libs) -ldispatch
./mainq probe
./mainq runloop; echo "exit: $?"
```

If the build can't find `-ldispatch`, repeat step 3 of the guide. The binary should record the real library:

```sh
readelf -d ./mainq | grep NEEDED | grep -i dispatch
```

## Reading the results

`probe` shows what libdispatch does. On today's code I expect a non-zero `high` that says `read end`, a `low` that says `write end`, and `readable after dispatch_async: high = 1, low = 0`.

| `runloop` result | What it means |
|---|---|
| `FAIL: the main queue block never ran` and `probe` shows a packed handle | The theory is confirmed. |
| `PASS` with a packed handle | The theory is wrong, or libs-base has changed. Look at how it's using the handle now before changing anything. |
| `FAIL: block ran, but the run loop is spinning` | The handle reaches the read end, but the byte isn't being cleared. |
| `probe` shows the read end isn't readable | The wakeup isn't arriving at all, which points into libdispatch. |

If the block never runs but other code does, `dispatch_async` to a background queue is still working. That helps separate this from a general libdispatch failure.

The test only covers this one path. Passing doesn't explain Menu or any other Gershwin behaviour by itself, but anything built on main queue blocks will depend on it.

## What I think the fix is

Fix it in NextBSD's `src/libdispatch`, so no GNUstep library needs a patch. CoreFoundation and libs-base call different functions, so they can be treated separately:

| Function | Used by | Change |
|---|---|---|
| `_dispatch_get_main_queue_handle_4CF` | libs-base | Return only the read descriptor |
| `_dispatch_get_main_queue_port_4CF` | NextBSD's CoreFoundation | Keep returning the packed value |
| `_dispatch_main_queue_callback_4CF` | Both | Read the pipe empty before draining the queue |

In `src/libdispatch/src/queue.c`, roughly:

```c
dispatch_runloop_handle_t
_dispatch_get_main_queue_port_4CF(void)
{
	dispatch_queue_main_t dq = &_dispatch_main_q;
	dispatch_once_f(&_dispatch_main_q_handle_pred, dq,
			_dispatch_runloop_queue_handle_init);
	return _dispatch_runloop_queue_get_handle(dq->_as_dl);
}

dispatch_runloop_handle_t
_dispatch_get_main_queue_handle_4CF(void)
{
	dispatch_runloop_handle_t handle = _dispatch_get_main_queue_port_4CF();
#if defined(__unix__) && !defined(__linux__)
	return (dispatch_runloop_handle_t)(uint32_t)DISPATCH_RUNLOOP_HANDLE_RFD(handle);
#else
	return handle;
#endif
}
```

And at the start of `_dispatch_main_queue_callback_4CF`, before the queue is drained, so that a wakeup arriving during the drain isn't lost:

```c
#if defined(__unix__) && !defined(__linux__)
	{
		char buf[64];
		int rfd = DISPATCH_RUNLOOP_HANDLE_RFD(
				_dispatch_runloop_queue_get_handle(_dispatch_main_q._as_dl));
		while (read(rfd, buf, sizeof(buf)) > 0 || errno == EINTR) {
		}
	}
#endif
```

The pipe is non-blocking, so the read stops as soon as it's empty. If CoreFoundation reads the same pipe, the second reader just finds it empty.

After the change, `probe` should report a single descriptor, `read end`, and `runloop` should print `PASS`.

**Alternatives I'd rule out:**
- **Patching libs-base**, as Gershwin does with `nsrunloop-4cf-64bit.patch`. It works, but it means carrying a GNUstep patch.
- **Switching to `eventfd`.** It would make the handle a single descriptor, but libs-base only clears an eventfd on Linux, so libdispatch would still have to do the clearing.
