# darling-webkit-host

A Linux service that renders web pages with one of the host's own web engines, meant to back `WebKit.framework` in [Darling](https://github.com/darlinghq/darling). A guest application would connect to it over a Unix socket, send navigation and JavaScript requests, and get frames back.

**Status:** an experiment. The host side works, but nothing in Darling connects to it. With its `webkit` component, Darling builds [darling-webkit](https://github.com/darlinghq/darling-webkit) instead, a port of WebKit that runs inside the guest. Open problems are in [KNOWN-ISSUES.md](KNOWN-ISSUES.md).

## Backends

| Name | Engine | Needs |
|---|---|---|
| `webkitgtk` | WebKitGTK | a display when it runs (Xvfb is enough) |
| `chromium` | Chromium, over the DevTools Protocol | a Chromium binary when it runs |

The first available one is used, in that order. Pick one with `--backend NAME` or the `DWB_BACKEND` environment variable.

## Build

You need CMake 3.16 or newer, a C11 compiler, pkg-config, GTK 3 and WebKitGTK 4.1 (`webkit2gtk-4.1`).

```sh
cmake -B build
cmake --build build
./build/darling-webkit-host --list-backends
```

## Render a page

```sh
./build/darling-webkit-host --backend chromium --size 1280x800 --watch 2000 --render https://example.com out.jpg
```

This loads the page, watches it for 2 seconds and writes the last frame. Only the `chromium` backend writes the file, as a JPEG. Frames from `webkitgtk` aren't saved yet (see the known issues).

| Option | Effect |
|---|---|
| `--size WxH` | View size, 1280x800 by default |
| `--settle MS` | Wait before the first `--eval` and the first frame |
| `--eval JS` | Evaluate JavaScript and print the result |
| `--watch MS` | Take a frame every 250 ms for this long and count the different ones |
| `--eval2 JS` | Evaluate again after `--watch`, for example to see whether a video has advanced |

The exit status is 0 only when the frames changed during `--watch`. A static page, or a run without `--watch`, exits with 6 even though it rendered and wrote its file.

## Serve a guest

```sh
./build/darling-webkit-host --serve /tmp/dwb.sock
```

The message format is in [`src/protocol.h`](src/protocol.h). `src/dwb_client.c` is a client for it, meant for the guest side.

## Test

There's no CTest suite. The two test programs connect to a running service, and take its socket as their argument:

```sh
./build/clienttest /tmp/dwb.sock
./build/shmtest /tmp/dwb.sock
```

`clienttest` covers navigation, resizing, events and errors, and `shmtest` the shared-memory frames. Both load `https://example.com`, so they need network access. They also create their shared-memory file in a hardcoded directory: change that path in the sources before you build them.

`DWB_DEBUG_WK` and `DWB_DEBUG_CDP`, set to any value, print what the `webkitgtk` and `chromium` backends are doing.
