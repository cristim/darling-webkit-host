# Known issues and open work: darling-webkit-host

Status as of 2026-09-27. Verified by running, not by inspection.

## Working, verified

- Backend interface + priority-ordered registry with runtime auto-selection.
  `--list-backends` reports both installed engines. `DWB_BACKEND` or
  `--backend` overrides selection; an unknown name fails loudly.
- `webkitgtk` backend renders real pages: correct colours, antialiased text,
  read off the view's GdkWindow. Same engine as macOS WebKit, so this is the
  fidelity backend.
- `chromium` backend renders over CDP. Handshake, navigation, and frame capture
  all verified against Chromium 153; frames come back as JPEG at the requested
  size (800x600 for `--size 800x600`).
- Both backends decode and play H.264 - see below.

## Verified working: H.264 playback

The media stack is confirmed good. A bare `<video autoplay muted>` pointed at a
known H.264+AAC file reports:

```
t=2.77 dur=10.0 paused=false readyState=4 w=640x360 err=none buffered=10.0
```

`currentTime` advanced, `paused=false`, `readyState=4` (HAVE_ENOUGH_DATA),
correct 640x360 geometry, no error. So the host engine decodes and plays H.264,
and the autoplay gate is open (`media_playback_requires_user_gesture` disabled).
This is the answer to the question the whole proxy rests on, and it is positive.

## Open bugs

1. **Capture fidelity is improved but playback is flaky.** Frames now change
   during a watch window (`distinct_frames=3` over 8s, previously 1), so
   `gdk_pixbuf_get_from_window` is sampling a current surface once pending
   paints are pumped first. However the H.264 page played on one run
   (`t=2.77 readyState=4`) and did not play at all on the next
   (`readyState=0 w=0x0 dur=live buffered=0`). Same code, same URL. The media
   stack is capable of playing (proven) but start-up is not reliable, so
   "playback works" should be read as "playback can work", not "playback works".

2. **Frame size is device pixels, not logical.** `--size 640x480` yields a
   1280x960 surface because the host display is HiDPI and GDK negotiates scale 2.
   `GDK_SCALE=1` is set before GDK initialises but the compositor's own
   advertisement wins. This is correct GTK behaviour rather than a bug, but the
   frame header should carry both logical and device geometry so a guest can
   scale, and callers must budget 4 bytes per device pixel.

   This is already much better than before the GdkWindow capture change, where
   the size was the page's full content size (2512x1500, 15MB) regardless of
   the request.

3. **`chromium` screencast is now decoded, but capture still goes through
   `Page.captureScreenshot`.** Screencast frames were arriving all along with
   valid JPEG data; they were being discarded because every drain passed a NULL
   handler to `ws_pump`, which drops messages. Both that and a use-after-free in
   `cr_wait_reply` are fixed, and the backend now renders and reports
   `distinct_frames=2`. `render()` still prefers `captureScreenshot` for
   on-demand grabs because it is request/reply and cannot silently stall the way
   a push-based cast can; a screencast frame is used when one is buffered.

4. **YouTube itself still does not start.** Metadata resolves (duration 213.1s,
   854x480, no error) and buffering works (31.6s then 42.3s buffered), but
   `currentTime` stays 0.00 with `paused=true` and `readyState=1`. Given that a
   bare `<video>` plays fine, this is YouTube's own gate rejecting a synthetic
   `video.play()` as an untrusted event, not a decode failure. Not yet
   circumvented, so "YouTube plays" remains unproven end to end.

5. **First eval on a media page can time out.** A page whose first eval lands
   while the media subsystem is still starting returns "javascript evaluation
   timed out" even though a later eval on the same page succeeds. Bounded
   correctly, but it makes single-shot probes unreliable on media pages; use
   `--settle` generously.

6. **`--render` saves nothing with the `webkitgtk` backend.** That backend
   returns `DWB_PIXEL_RGBA` or `DWB_PIXEL_RGB` frames, and `main.c` only writes
   `DWB_PIXEL_JPEG` and `DWB_PIXEL_BGRA` ones. There is no error message either.
   Found by reading the code.

7. **The build needs WebKitGTK even though CMake treats it as optional.**
   Without `webkit2gtk-4.1`, CMake leaves out `webkitgtk.c`, but `registry.c`
   still refers to `dwb_backend_webkitgtk`. Found by reading the code.

8. **`clienttest` and `shmtest` create their shared-memory file in a hardcoded
   home directory**, so they fail on any other machine.

## Bugs already found and fixed

- `header[10]` in the WebSocket sender could not hold header+payload; the
  payload was written past the end of the array. This was the real cause of the
  CDP `-32700` parse errors, not the JSON.
- `"params":}` was emitted for parameterless commands, which every command
  rejects. Now `{}`.
- `devtools_http_get` read until EOF; Chromium ignores `Connection: close`, so
  it blocked forever. Now `SO_RCVTIMEO` plus read-until-`]`.
- `/json/list` needed read-until-complete (the key lands in a later segment than
  the first read), and its first entry is a `background_page` from an omarchy
  extension, not a page. Now prefers `"type": "page"`.
- `/usr/bin/chromium` is a launcher stub that rewrites argv and drops the value
  of a split `--remote-debugging-port`. The `=` form is required.
- The spawned browser inherited stdout, so any caller reading our output never
  saw EOF. Child stdio now goes to `/dev/null`.
- `pump()` used blocking `g_main_context_iteration(NULL, TRUE)`, which sits
  until an event arrives, so every deadline in the backend was unreachable. Now
  non-blocking with a short sleep. This was a real hang risk for the guest's
  navigation call, independent of bug 1.
- WebKitGTK 2.52 API: `WebKitLoadEvent` has no `FAILED` member;
  `get_snapshot` is 6-arg async; `evaluate_javascript_finish` returns
  `JSCValue*`; the setting is `media_playback_requires_user_gesture`.

## Not attempted

Backends for `webkit2gtk-5.0`, WPE, QtWebEngine, CEF and Playwright WebKit. None
are installed on this host, so they would be untestable code. The interface
takes a new engine as one file plus one line in `registry.c`; CMake already
gates compilation on the dependency being present.

The guest half. `--serve` implements the host side of the protocol (PR #4), and
`clienttest` and `shmtest` exercise it from the host, but nothing in Darling
connects to it yet.
