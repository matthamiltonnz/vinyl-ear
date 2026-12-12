# Working notes for this repo (agent memory)

Home Assistant add-on: identifies the record playing on a turntable by listening to a
microphone or a line input, asking Shazam, and publishing the result over MQTT with Home
Assistant discovery. The same capture can be recorded - stereo, 16-bit, 44.1/48 kHz, FLAC
or WAV - a side at a time, for ripping. Python 3, `shazamio` for Shazam, `paho-mqtt` for
publishing, ffmpeg for decoding and for the FLAC encode; no framework, no tests directory.

Version lives in two places and both must be bumped together:
`vinyl_ear/config.yaml` (`version:`) and `VERSION` in `vinyl_ear/app/main.py` (that is
what the startup banner prints). Current: **0.11.71**.

```
vinyl_ear/config.yaml      add-on manifest: audio: true, homeassistant_api: true,
                           map: config:rw + share:rw (rips), options + schema
vinyl_ear/Dockerfile       python:3.11-slim + ffmpeg + pulseaudio-utils
vinyl_ear/app/main.py      everything: capture, noise gate, Shazam, artwork cache,
                           MQTT discovery, rip recorder, run loop, the ingress web UI
                           (aiohttp server + the page it serves, as one string) and the
                           radio stream (a second aiohttp server + one ffmpeg)
vinyl_ear/run.sh           sets PULSE_SERVER to /run/audio/pulse.sock when present
vinyl_ear/translations/en.yaml
                           names and descriptions for the add-on's option form
lovelace/*.yaml            card/view YAML that is pasted or patched into Lovelace
repository.yaml            makes this repo an add-on repository
```

## The live installation this was built against

This repository is public, so host addresses, the SSH user, the microphone source name
and the broker address are **not** in it. They live in `AGENTS.local.md` beside this file,
which is gitignored — read that before touching the live installation. Everything below
is architecture, not addresses.

- Home Assistant OS **2026.11.0** on a home LAN, reached over SSH as the Advanced SSH
  add-on's user with passwordless `sudo` (the `ha` CLI is **not** authorised from there,
  but `docker` is).
- Installed as a **local add-on** from `/addons/vinyl_ear` → container
  `app_local_vinyl_ear`. Editing this repo is not enough: the add-on must be
  **Rebuilt** from the Add-on page. Hacks inside the running container do not survive it.
- Microphone: a USB webcam microphone; the model and its exact PulseAudio source are in
  `AGENTS.local.md`. The go2rtc "Turntable" stream is video-only (`/dev/video0`, mjpeg),
  so the mic is free.
- A line input is being added (Behringer UCA202/UCA222: line level, 16-bit, 44.1/48 kHz,
  stereo) so the listener hears the record rather than the room and so sides can be
  ripped. Its source name goes in `AGENTS.local.md` and in the add-on's `source` option -
  with two capture devices the auto-pick is not deterministic.
- Capture gain was 12 % (-55 dBFS) when this started, i.e. deaf; 45 % works. Set with
  `pactl set-source-volume <source> 45%` over `PULSE_SERVER=unix:/run/audio/pulse.sock`.
- Room noise floor measured **-35 dBFS**; music measured about **-23 dBFS**. That is why
  a fixed -45 dBFS gate failed (see gotcha 6).
- MQTT: Mosquitto add-on, broker on the HA host (`AGENTS.local.md` has the address and
  port), user and password in the add-on options (never in this repo). Topics live under
  `vinyl_ear/<device_name>/`.
- `device_name` (default `turntable`) drives the HA device, the entity ids
  (`sensor.vinyl_ear_<device_name>_now_playing`,
  `binary_sensor.vinyl_ear_<device_name>_audio_detected`), the topic prefix and the
  artwork filename. Documentation must never present `turntable` as fixed.
- Artwork is cached to `/config/www/vinyl-art/<device_name>.jpg` and published as

## Lovelace

Storage-mode dashboard, so views are edited by patching
`/config/.storage/lovelace.lovelace` (JSON) **with Home Assistant stopped**, then
`docker start homeassistant`. HA caches the dashboard config at startup, so a file edit
alone shows nothing; and an open editor tab writes its stale copy back over any patch
when the user presses Done. Take a `lovelace.lovelace.bak-<timestamp>` copy every time.

With Home Assistant stopped its container cannot `docker exec`, so patch from a one-off
container built on the same image (it has PyYAML):
`sudo docker stop --timeout 60 homeassistant` then
`sudo docker run --rm -i --volumes-from homeassistant --entrypoint python ghcr.io/home-assistant/generic-x86-64-homeassistant:<version> -`
with the script on stdin. `-v /config:/config` does **not** work on HAOS (there is no such
path on the host), and `/tmp` bind mounts come up empty, so keep the patch self-contained.
Also note that `card_mod` and markdown templates are rendered *server side* through the
`render_template` websocket call: a broken one shows up in `docker logs homeassistant` as
`Error while processing template: Template<template=(...)` — check that log after every
dashboard change, and remember a client that was already open keeps re-rendering its old
copy, so errors can appear for a minute after the restart. Parse every template with
`jinja2.Environment().parse()` before writing the file; a stray `{%- endif %}` closing the
wrong `if` is exactly how a working pill turns into "Encountered unknown tag 'else'".

Relevant cards on that installation:

- View `views[0]` (title in `AGENTS.local.md`) → `vertical-stack` → **card 6** is the turntable
  conditional: `vertical-stack [ markdown(details), horizontal-stack[ markdown(artwork),
  webrtc-camera(square) ] ]`, gated on `input_boolean.activity_turntable == on`.
- View `Turntable` (path `turntable`): `type: panel`, one `custom:webrtc-camera` with a
  `card_mod` pill (`ha-card::after`) — this is the one that gets cast to the TV.
- `custom:webrtc-camera` comes from the WebRTC integration; `lovelace-card-mod` is
  installed, so `card_mod` is available everywhere.

Both turntable cards hide themselves when nothing is named — that is the rule the user
asked for in 0.6.6: no "Nothing playing" line, no "track not identified" placeholder, no
pill over the camera until there is an artist, album or title to put in it. An unrecognised
track keeps the artist and sleeve from the last answer and drops its own line; the add-on
publishes an empty `display` for idle and for "audio but nothing known", so the templates
test the attributes rather than the state string. `lovelace/turntable-remote-stack.yaml`
and `lovelace/turntable-overlay-card.yaml` are the two files that mirror this dashboard;
patch the storage file from those, do not hand-edit the JSON.

## Gotchas, with the symptom that exposed each

1. **ALSA cannot reach USB mics inside a container on HAOS.** `ffmpeg -f alsa -i hw:1,0`
   fails with EIO/EBUSY (PulseAudio holds the device and `/proc/asound` is absent), and
   PortAudio enumerates nothing — which is why
   [shazam2mqtt](https://github.com/TigreGotico/shazam2mqtt) cannot work here, and
   [ha_shazamio](https://github.com/iamjoshk/ha_shazamio) does not capture at all. Use
   the PulseAudio socket `/run/audio/pulse.sock` with `parec` or `ffmpeg -f pulse`;
   add-ons with `audio: true` get it mounted automatically.
2. **CSS hex escapes swallow the next character.** `"Laufey\ABest Friend"` parsed as
   `\ABe` (U+0ABE) followed by `st Friend`, shown as "Laufey*lst Friend";
   `"sombr\Adime"` parsed as `\Ad` (soft hyphen) followed by `ime`, shown as "sombrime".
   Always use the six digit `\00000A` for a newline inside a CSS `content` string; in a
   YAML block that is written `'\\00000A'`.
3. **The markdown renderer drops `display: flex`** on a wrapping `<div>`, so an image and
   its text stack instead of sitting side by side. `float: left` on the `<img>` works, as
   do plain `<div>`/`<img style>` blocks.
4. **`picture-elements` is not safe on every client.** On an Android 14 device running
   Chrome 92 it produced a "Configuration error" card while the frontend logged
   `SyntaxError: Unexpected token '{'` — a lazily loaded chunk that browser cannot parse.
   Prefer cards already proven on the target screen.
5. **`/local` is cached for 31 days, 404s included.** `curl -I /local/…/x.jpg` returns
   `Cache-Control: public, max-age=2678400`, and a *missing* file returns that same header
   with a 404. A fixed artwork path (`/local/vinyl-art/<device_name>.jpg`) therefore pins
   whatever the Cast display fetched first — usually a 404 from before the first match — and
   it stays blank for a month however often the add-on rewrites the file behind it. The panel
   pill now uses the epoch-tagged `artwork` attribute for `background-image` (a new URL per
   cover, so the browser must refetch) and keeps the fixed path only as the fallback for when
   the attribute is absent. The pill's text template updates normally on each state change,
   so the style *is* re-rendered; it was the cache, not the renderer, that hid the cover.
   That still left the cover unpainted on the cast while the *same* URL loaded fine in the
   markdown `<img>` beside the camera, so the pill also paints it with
   `ha-card::before { content: url('{{ art }}') }` — real replaced content rather than a
   background. If it ever goes missing again, compare the two: markdown `<img>` working and
   `::before` not means the trouble is painting, both failing means the URL or the file.
   It was still missing on the cast with all of that in place (0.6.6): the pill's *text*
   rendered, so painting was fine and it was the image request that failed — and the only
   artwork URL that cast had ever been given was the fixed-path fallback, because the pill
   painted `url('/local/vinyl-art/<device>.jpg')` whenever the state carried no `artwork`
   attribute (idle, or a record nobody had named). That path is the cached 404. The add-on
   now writes each cover to `<device_name>-<epoch>.jpg` and publishes that path, so no
   client ever sees the same artwork URL twice; the fixed `<device_name>.jpg` is only kept
   in step for anything else that points at it. The cards no longer fall back to it at all. A cast
   receiver does not paint a CSS `background-image` on `ha-card::before`, so if the sleeve is
   missing on the TV while the text block still renders, check that the pill's `::before` still
   says `content: url('{{ art }}')` and has not drifted back to `content: ""` plus a background —
   it had, and that is exactly how the cover stopped reaching the cast.
6. **A fixed noise gate is useless in a quiet-ish but not silent room, and a clever one
   can silence the listener.** At -45 dBFS in a -35 dBFS room every chunk counted as
   audio: the state never cleared and Shazam was called every 30 s on noise. But taking
   the tenth percentile of the last 30 s as a "noise floor" is wrong while a record plays
   — that percentile is the quiet part of the *music*, so the gate climbed to -28 dBFS,
   above the record's own dips, and because one chunk below the gate emptied the clip no
   lookup ever completed again (symptom: heartbeats and nothing else for ten minutes).
   Now `room_floor()` accepts a window only when its p10 and p90 are within
   `NOISE_SPREAD_DB` (6 dB) — noise is steady, music is not — over a
   `FLOOR_WINDOW_SECONDS` (2 min) window, and `calibrate_threshold()` is asymmetric: a
   *lower* gate is taken immediately (it only costs a lookup the back-off handles) while a
   *higher* one needs five minutes without a single recognition
   (`FLOOR_LEARN_AFTER_SECONDS`), starting at boot. Steadiness alone is not enough:
   compressed pop is flat to within 1 dB for a whole side, and 0.6.3 learned a -28 dBFS
   "floor" from a record that was playing (gate -22, above the music) on the first
   calibration after a restart, because `last_identified_at` was `None` then. A clip also
   survives `GATE_HOLD_SECONDS` (1 s) below the gate, so a dip in the music cannot throw it
   away. The heartbeat prints floor, gate, the share of the last 30 s above the gate and
   how long ago Shazam was last asked, which is what made all of this diagnosable.
   It was *not* enough for 0.6.4 in the field: a record started 8.5 h after boot, Shazam
   refused one clip, and `calibrate_threshold()` raised the gate from -45 to -23 dBFS on a
   2 min window of the record itself — above the music, which measures about -26. The
   panel showed "Nothing playing" for seven minutes because only the loudest passages
   crossed the gate, so clips never filled and, after `silence_clear_seconds`, the state
   was cleared. `last_identified_at` is the boot time, not `None`, so "5 min without a
   recognition" is true immediately whenever a record starts on an add-on that has been
   up a while. Three guards now (0.6.5): the clock runs from `segment_started_at` (when
   the current uninterrupted stretch of sound began) rather than from boot, a raise needs
   `FLOOR_LEARN_FAILURES` (4) refusals from Shazam, and a raise is refused when the floor
   it was measured from sits within `SILENCE_MARGIN_DB` of `music_level` (the median level
   at which a track was last named) — a floor that close to the music is the record, not
   the room. Keep that test on the *floor*, not on the gate: this room's hum is about
   8-10 dB below the music, so the gate has to be allowed up to `floor + 6` (about -28)
   once the record stops, or the hum keeps the state alive forever. Verified with a
   scratch harness (fake clock, synthetic chunks - see *Testing without a turntable*): on the
   deployed 0.6.4 the "music, nothing named" case raised the gate 40 s in and left the
   state OFF; 0.6.5 does not raise, still raises for a genuine steady hum (after 5 min and
   4 refusals instead of 40 s), and keeps the album of a side Shazam stops answering
   mid-way.
7. **The supervisor's Home Assistant API needs `homeassistant_api: true`.** Without it the
   `active_entity` poll returns 401; the code raises `GateUnavailable`, logs **once** and
   disables the gate instead of warning every 5 s.
8. **Apple's artwork URLs expire**, and other clients (a TV) may not fetch that CDN at
   all, which is why the cover is cached beside the HA config and served from `/local`.

  `/local/vinyl-art/<device_name>.jpg?v=<epoch>`; the untouched CDN URL is kept in
  `artwork_remote`. Needs `map: config:rw`.
9. **A second `parec` on the same USB source can come back as digital silence.** Measured
   here: with the add-on already reading the USB webcam's source, a second `parec` on it
   returned 12 s of exact zeros (peak -270 dBFS) while the first stream was hearing music.
   That is why the rip is not a second reader: `audio_reader()` takes a `tap` callback and
   the same chunks go to `rip_worker()`, so recording and Shazam share one capture. It also
   means the rip cannot drift out of step with what the listener hears, and there is no
   "which stream is the real one" question when a line input is added.
10. **A line input needs a phono preamp, and the channel count must come from `pactl`.**
   The UCA202/UCA222 (and any USB class-compliant interface) is line level, 16-bit,
   44.1/48 kHz stereo — it is not a phono stage, so the turntable must arrive with RIAA
   equalisation already applied. `source_channels()` reads the `s16le 2ch` column of
   `pactl list short sources`; asking `parec` for `--channels=2` on a mono source gets a
   duplicated mono channel, and asking for mono on a stereo one throws half the signal
   away, so the count is discovered rather than assumed. With two capture devices plugged
   in, `source` must be set explicitly, because "the first non-monitor source" is not stable —
   and it is *not* what the add-on's **Audio → Input** selector sets: that only changes the
   PulseAudio default source. Since 0.11.8 `find_source()` asks `pactl get-default-source`
   first and uses it when it is a capture source, so the Audio selector now does what it looks
   like it does; the first-non-monitor fallback only applies when that default is a monitor or
   missing. With three capture devices attached here (webcam, UCA202, CSCTEK) the webcam wins
   that fallback, which is how a freshly selected line input kept being ignored.
11. **A rip command was only served when audio arrived.** `rip_worker()` looked at
    `commands` and then sat in `await tape.get()`, so pressing Stop — MQTT switch or web UI —
    while the capture stream was silent *or gone* did nothing until the next chunk arrived.
    With `parec` alive that is 0.1 s and invisible; with it dead the rip could not be stopped
    at all (not even by `rip_max_minutes`, whose check was also behind the read). The worker
    now uses `tape.get_nowait()` and sleeps `RIP_POLL_SECONDS` (0.5 s) when the tape is empty,
    which serves commands and the time limit whatever the audio is doing. Found by feeding
    `rip_worker()` a hand-made tape: the fake reader stopped, and `OFF` sat in the queue
    while the state stayed `recording`.
12. **PulseAudio's volume is cubic, and `pactl` needs the resolved source name.** Raising a
    source from 50 % to 63 % is +6 dB, not +26 %: the software volume curve is cubic, so
    `dB = 60·log10(percent/100)` and the inverse is `percent = 100·(linear·10^(dB/20))^(1/3)`
    (`percent_to_db()` / `volume_for_delta()`). Getting this wrong makes auto-gain lurch by
    20 dB and clip the side. The other trap is the name: `cfg.source` may be empty (auto-pick)
    and `find_source()` decides at startup, so `calibrate_gain()` is given the *resolved*
    name — that is why `rip_worker()` takes `source`. Also: the volume is a property of the
    source, not of the rip, so it changes what the listener hears too, and it does not survive
    an audio-container restart.
13. **A gap in a recording is not silence.** `find_track_gaps()` runs on the peak level of each
    chunk as it was written, so surface noise in a gap (which can sit only 15-20 dB under the
    music) is what it sees, not digital zero. That is why the threshold is *relative* — the
    side's own 90th percentile minus `TRACK_GAP_DEPTH_DB` — rather than the noise gate or a
    fixed dBFS: a quiet classical side and a loud compressed side both split correctly, and a
    quiet passage 10 dB down is not mistaken for a break. It is still a heuristic, so the
    whole-side file is never deleted, and a side with too many or too few gaps is left whole.
14. **The split happens after the rip is reported idle.** `stop_rip()` closes and encodes the
    file, calls `report()` (which is what publishes `state: idle`), *then* splits. A test (or
    a script) that polls for `idle` and immediately cancels the worker throws away the split
    mid-flight, which looks exactly like "splitting never ran" — no "Split …" event and no
    track files. Wait for the `Split …`/`No track gaps` event instead. In the add-on itself
    the same window is why the web UI can show idle while tracks are still appearing.

15. **ICY metadata is counted per listener, in bytes of audio actually sent.** `metaint` is
    announced once, in the response header, and then the stream must put a metadata block at
    exactly every `STREAM_METAINT`-th *audio* byte — not per MP3 frame (we never see frame
    boundaries; ffmpeg's output is an opaque pipe) and not on a timer (a timer drifts against
    the byte count and the client reads garbage). Two listeners also start at different
    offsets, so the counter cannot be shared. Get this wrong and players either resync
    constantly or show no title at all; `ffprobe` on the extracted audio is what proves the
    bytes between blocks are still decodable.
    The FLAC stream therefore carries **no** ICY at all: `icy-*` headers are only sent for
    mp3, and the writer skips the metadata blocks entirely for FLAC. Injecting them anyway
    would be worse than having no title — every decoder would have to resync around garbage —
    so `/now-playing` is the metadata for that case, and the README says so.
16. **The stream tap must not be able to stall the capture.** `audio_reader`'s `tap` awaits the
    rip queue and then *pushes* to the encoder with `put_nowait`. If the encoder is fed with a
    blocking `await`, one ffmpeg hiccup (or a full queue because ffmpeg died) stops `parec`
    being read, which stops Shazam, the gate, the auto-rip and the rip itself — the whole
    add-on freezes with no obvious symptom. Dropping audio for the stream is always the right
    trade.
17. **A `RipRecorder` lives as long as the worker, so its settings must be read at `start()`.**
    When the format became a live setting, snapshotting `cfg.rip_format` in `__init__` meant
    every rip after the first kept whatever the format was when the add-on booted — the UI said
    `wav`, the files came out `flac`. It is read in `start()` instead, so one side cannot change
    format half way through and the next side still picks the new setting up.

18. **Auto-rip that starts on its own is not what ripping a record wants, and a silent
    recording is not a finished side.** One `rip_auto` switch meant both halves, so the only way
    to get "stop when the side ends" was to also accept a rip appearing whenever the room got
    loud enough for three seconds. 0.11.0 splits it into `rip_auto_start` (default off) and
    `rip_auto_stop` (default on). The stopping half needed a second guard as well: quiet for
    `rip_auto_stop_seconds` used to be enough, which ended a hand start while the record was
    still being brushed, so a stop now also requires that this rip has heard music. And because
    a hand start begins before the needle drops, the finished file carries the run-in: with
    `rip_trim` on (default), `trim_rip()` cuts the run-in and run-out, keeping
    `TRIM_LEAD_SECONDS` (0.5 s) of music on either side, on the same percentile test
    (`loud_window()`) that `find_track_gaps()` uses, and a side whose levels never rise above
    the gate is left alone rather than trimmed to nothing. A WAV is cut with a stream copy,
    which is sample accurate; a FLAC is *re-encoded* (`-c:a flac`, still lossless) because a
    `-c copy` cut keeps the original STREAMINFO, so the trimmed file still claims the whole
    side — `ffprobe` said 44 s for 11 s of audio, and every player would agree with it. The
    split then runs on the trimmed
    timeline with the cut offset added back to each cut point. Setting `recorder.frames` to the
    trimmed length and reporting again is what keeps the published duration honest — the
    retained payload had already gone out with the untrimmed side.
19. **A source can be suspended — or `RUNNING` and delivering nothing — and nothing in the
    add-on noticed.** Diagnosed on the live box after 0.11.1 went in: `parec` alive and
    attached, `pactl` calling the source `RUNNING`, the page showing `level: null`, no
    heartbeat, and nothing in `docker logs` after startup — because the read on `parec`'s pipe
    was blocked, and the chunk loop, the gate, the lookups, the rip and the heartbeat all live
    behind that read. `pactl suspend-source <source> 1` reproduces it within `CAPTURE_STALL_SECONDS`,
    which is what the audio server does to an idle source: a `parec` that connects while it is
    suspended never gets a byte. Digital silence is *not* this — a silent source still sends
    bytes, so "no chunk for 30 s" always means the source, never a quiet room. Now
    `audio_reader()` supervises `capture_stream()`: a read that times out kills the process,
    asks `pactl suspend-source <name> 0` to resume the source and reopens with a growing
    backoff. That timeout has to be `asyncio.wait({read}, timeout=…)`, **not** `wait_for`:
    cancelling a task that waits on `asyncio.to_thread` does not interrupt the thread, and
    `wait_for` awaits that cancellation, so a blocked pipe left the timeout hanging for ever —
    the first version of this fix looked exactly like the bug it was meant to catch. Meanwhile
    `run()`'s loop takes the queue with `asyncio.wait_for` and notes "No audio
    from the source for 30 s — capture stalled?" (then every `CAPTURE_WARN_AGAIN_SECONDS`) and
    "Audio is back after …" when it returns. Verified live by suspending the source: the
    warning, the reopen and the notes all appeared, and unsuspending brought the level back.
20. **`status["auto"]` is written by the chunk loop, so it goes stale on a silent input.** The
    Rip panel said "auto-rip off" while both boxes were ticked: the settings row reads `cfg` on
    every poll, but the auto flags were a snapshot the loop refreshed — and a dead capture means
    no loop. `/api/status` now composes `auto` from `cfg` and takes only `holding` from the
    loop's dict. Any other field a task maintains for the page has the same trap: if it must be
    right when nothing is arriving, read it from `cfg` (or a store the writer is not the loop).
21. **The activity gate is silent, so a closed one looks like a dead add-on.** `active_entity`
    (`input_boolean.activity_turntable`) is the listener's on/off switch: when it is off the
    chunk loop returns before it touches `status["level"]`, publishes nothing and logs nothing
    — the page showed `level —`, `playing no` and an idle rip panel, which is exactly what a
    stalled capture looked like too. It only ever said so (`"%s is off"`) from inside the
    track-clearing branch, i.e. after a track had played. The gate is now a dict with two
    inputs — `apply_gate()` makes the entity win when its state is known and the **manual web
    switch** (`LISTENING_FILE`, `/data/listening.json`, off by default when absent) the
    authority when it is not, which is why an unreadable entity (`homeassistant_api` missing)
    falls back to the switch instead of a hard-coded True — and a failed poll keeps the last
    known answer rather than flipping the switch. The loop writes `status["active"]`, logs and
    notes the transition, and the page has an `activity` row naming the authority plus a
    Listening button (`POST /api/listening`, 409 when an entity owns it). Check that row
    before believing anything else on the page: `ticks: 1242` in the loop with `level: None`
    was this, not a stall.
22. **A green turntable camera is the go2rtc h264 template, not the camera.** A new light went in
    and the picture turned green: white plastic in frame read R98/G193/B106. The v4l2 controls
    looked guilty (`white_balance_automatic: 0`, `white_balance_temperature: 5000`,
    `auto_exposure: 1` manual, `exposure_time_absolute: 60`, `gain: 32`), but sweeping the
    temperature 2800→6500 moved R and B by only ±18 % and left G at 195 — a UVC temperature
    control is R/B gains around a *fixed* green, so it can never undo a green cast. The cast was
    a leftover `colorchannelmixer=rr=0.55:gg=1.0:bb=0.54` in the **h264 template** of
    `/config/go2rtc.yaml` (inside `ffmpeg:` → `h264: "… -vf
    lenscorrection=…,colorchannelmixer=…,hflip,vflip,format=nv12,hwupload"`): 98/193 = 0.51 and
    106/193 = 0.55 are exactly those two coefficients, so the camera was fine and the pipeline
    was dimming R and B by 45 %. That template is where white balance is tuned for this camera,
    and it also carries the lens correction and the hflip/vflip (the camera is mounted upside
    down), so edit the numbers, never delete the chain. `rr=1.08:gg=1.0:bb=0.98` for the
    current light gives white plastic 205/197/205 and the black record 112/107/116. Two useful
    facts: `/api/frame.jpeg?src=Turntable` is served from the *transcoded* pipeline, so it shows
    the mixer's effect (measure there, not from a raw capture — the device is busy while go2rtc
    holds it and a second `ffmpeg -f v4l2` fails with `Resource busy`); and `POST /api/restart`
    on port 1984 reloads the yaml without restarting the add-on. `v4l2-ctl` is not in the
    go2rtc image — `apk add v4l2-utils` inside the running container is enough for a tuning
    session and disappears when it restarts. The device defaults are
    `white_balance_automatic=1` and `white_balance_temperature=4600`, so a reboot drops the
    manual WB; auto WB lands within a few percent of 5000 K on this scene, so the mixer stays
    right either way. Because it is the *h264* template the correction applies to anything
    transcoded as h264, so a second camera would need its own template name (a source picks one
    with `#video=<name>`).

23. **The turntable stream was 66 Mbit/s of soft 1080p, and no camera setting explains it.** "Fuzzy
    and low res" on a 4K TV came from three things, only one of them a camera matter at all. The
    camera tops out at 1920x1080 (`v4l2-ctl --list-formats-ext`: MJPG 30 fps there, YUYV only
    5–7.5 fps), so the TV always upscales and 4K is not available. The old `h264` template ran
    `-rc_mode CQP -qp:v 23` with no cap and delivered **66 Mbit/s** at 1080p30 — more than a
    Chromecast on Wi-Fi will take (and this cast is *wired*, so bits were never the constraint), and
    it still looked soft because the source is a cheap webcam
    in a dim room. And the source's `framerate=25` was silently ignored, because the camera has
    no 25 fps mode at that size: it was really running at 30. Now the template is
    `-g 30 -bf 0 -profile:v main -rc_mode VBR -b:v 14M -maxrate 18M -bufsize 14M`, the source says
    `framerate=30`, and the stream measures 1080p30, Main/4.0, at about 14 Mbit/s — the *cast
    receiver* sets the ceiling, not the LAN: it plays Main at 14 Mbit/s happily but showed
    macroblocked, smeared black vinyl at 40 Mbit/s of High 4.1, and the pipeline does no
    sharpening at all (the camera does it, see below); CPU drops from ~230 % to ~160 %. Do not
    add `-level:v 4.0` — this driver rejects it and every producer then dies with `error=EOF`
    ("Failed to end picture encode"), and ffmpeg labels the stream 4.0 anyway. A cast-only second
    stream does not work either: go2rtc ignores a custom `#video=<name>` when the source is
    already h264, so no transcode ever starts. A first
    pass capped it at VBR 12 Mbit/s and made the
    picture visibly *worse*: the black vinyl is most of the frame, its chroma planes starved (a
    blue, blocky sheen over the record) and the sharpening then amplified that. Measure
    sharpness with `blurdetect`
    on a *static* crop — the platter and label rotate, which confounds it: tonearm crop 7.68 →
    6.63 and label 5.53 → 4.64 with `unsharp` in, and the same again at CQP 20 / 76 Mbit/s. But
    the metric is fooled by compression — the 12 Mbit/s stream scored *sharper* (label 4.28)
    while looking much worse — so compare side-by-side crops (`hstack` four frames of the dark
    vinyl) before believing it. Do not reach for `hqdn3d`: it costs +100 % CPU and measured no
    improvement (5.15/7.41 against 5.19/7.42 without it). go2rtc sits at about 230 % of this box's 4
    cores while streaming.
    Two camera-side things mattered and one did not. `sharpness` (0–6, **default 2**) is the
    webcam's own detail enhancement, and leaving it at the default is most of what "fuzzy" meant:
    blurdetect on the tonearm crop 15.41 at 0, 7.52 at 2, 4.43 at 4, 3.77 at 6 — it is set to
    **4**. `focus_absolute` (0–1023, manual) is a stub that changed nothing, but the lens is
    *physically* focusable: turning it sharpened the whole picture (same settings, 4.43 → 3.64,
    and a `/api/frame.jpeg` that grew from 120 KB to 190 KB), so check the lens ring before
    believing any control. Sharpening inside the camera also beats sharpening after the mjpeg
    decode — with the lens focused, `sharpness=4` alone measures 3.83/2.90 (tonearm/label) and
    the old `unsharp=3:3:0.8` only reached 3.64/2.86 for +60 % CPU — so there is no sharpening
    filter in the pipeline at all.
    `gain` 24 and 32 measured identical, and dropping gain needs a longer
    `exposure_time_absolute` (60 = 6 ms now), which blurs the spinning record — the platter is
    about 3.5 px/mm here and 33⅓ rpm is ~0.5 m/s at the rim, so 6 ms is ~11 px of motion and
    20 ms ~70 px. The scene is not stable: the light varies and the user's hand goes in front of
    the lens while records are changed, so only compare two settings taken within a minute of
    each other, and look at the frame before believing a number (one "best" measurement here was
    a hand across the lens).
    The v4l2 controls survive a `docker restart` of the go2rtc add-on, but nothing re-applies them
    after a USB power cycle or a host reboot (device defaults: `sharpness=2`,
    `white_balance_automatic=1`, 4600 K), so if the picture goes soft after a HAOS update, check
    those first.
    The turntable light is a KAJPLATS GU10 smart bulb (470 lm, colour and white spectrum) held at
    6535 K against the camera's manual 5000 K WB, in a small cupboard with plenty of light — so
    the noise floor is the sensor's own at gain 32, not the room. Changing its *temperature*
    invalidates the mixer: re-derive `rr`/`bb` from the white plastic speed buttons through
    `/api/frame.jpeg` (R, G and B should come out equal).
    White labels need exposure headroom, and `gamma` is the wrong lever for them: at full light
    and 6 ms the label's print clipped away, and gamma 130/160/200 only pushed it further into
    white (YAVG 65 → 94/124/158, print gone), while `exposure_time_absolute` 30 (3 ms) keeps the
    print readable at YAVG 78 and peak 143. Dimming the lamp and shortening the exposure are the
    same lever — exposure also halves the motion blur on the spinning record, so it is the better
    one. Casting: use Home Assistant's own path (`camera.play_stream`, or a live camera card on
    the cast dashboard), because HA remuxes into proper HLS. Do *not* hand a Chromecast go2rtc's
    `http://<host>:1984/api/stream.m3u8?src=Turntable` directly: its segments are video-only TS
    with no PAT/PMT (2 969 packets, every one PID 0x100), which ffmpeg cannot even identify as a
    stream, so a receiver may fail or paint garbage. Casting the dashboard instead renders the
    panel view at the receiver's own resolution, which is one way a 1080p stream ends up looking
    soft on a 4K panel — and a cast frozen on the last album is a dead session, not a dead
    stream: check `/api/streams` for a consumer with a `CrKey` user agent and
    `ps ax | grep ffmpeg` in the HA container, and if neither exists the TV is showing a frozen
    page that only re-casting clears (it does not reconnect by itself, and every go2rtc restart
    kills the producer the session was attached to). In this install the cast is a Node-RED
    `cast.show_lovelace_view` of the `turntable` panel view, so what the TV shows is that view as
    rendered by the receiver: the metadata pill is a `card_mod` overlay and renders fine, but the
    camera tile has to be a card the receiver can actually play — a stock `camera` card with
    `camera_view: live` goes through HA's own HLS, while `custom:webrtc-camera` depends on the
    receiver doing WebRTC and leaves a frozen frame when it does not.

    The cast picture now carries its own metadata: 0.11.9 writes
    `<device_name>-cast-line1.txt` ("artist - title") and `-cast-line2.txt` ("album · year") into
    `/config/www/vinyl-art/` on every change, and a single space when nothing is known. The
    go2rtc `h264` template draws them with two `drawtext` filters (`textfile=…:reload=1:
    expansion=none`, white glyphs on a black border, bottom left) ahead of `format=nv12,hwupload`,
    which costs about +7 % CPU (167 % with it, 160 % without) and needs no stream restart — the
    text follows the record because drawtext re-reads the file every frame. A space draws nothing,
    which is why the border is a text *border* and not `box=1`: an idle box would paint a black
    rectangle. A sleeve image cannot be overlaid the same way — ffmpeg reads the image once, so it
    would need the producer restarted per cover, which stalls the cast.

    **Every number above belongs to the camera that was in the cupboard then. It was replaced on
    2026-12-10 by a generic 1080p UVC module (`0bda:58b0`, "OnLan-CS30"; MJPG 1080p30 only, no
    `gain` control, `exposure_time_absolute` min 50 = 5 ms) and the whole chain was re-checked.**
    Both `lenscorrection` and `colorchannelmixer` came out of the `h264` template: they were
    tuned to the dead lens, and a negative `k1` is not neutral — it leaves the centre 1:1 and
    zooms the edges about 1.5x, so the old template was quietly a crop, which is why the record
    used to fill the frame and now the turntable does. `rr=1.08` had the same problem in colour:
    the new camera's white plinth measures neutral (means 155/158/157, 166/166/166) and the old
    mixer would have pushed it 8 % red. The quickest way to see what a lens correction was
    doing is to apply the old one offline to a fresh frame — it reproduced the old picture
    exactly. What the new camera *did* need was `gamma`: at its default 200 the vinyl went grey
    and the label print (darkest 10 % of the label at luma 210) disappeared, at the minimum 100
    it is 143 and the grooves read, so `gamma=100` is what is set. Exposure is already at its
    floor, so the lit plinth and the label paper clip about 21 % of the frame at any setting —
    that is the 470 lm lamp, not a control. `hflip,vflip` stayed, and the `FINO` badge reading
    upright on the frame is how that was checked.


24. **An unplugged line input is not silence, it is DC — and the gate believes it.** With the
    Behringer UCA202 selected but nothing feeding it, `parec` returned 3 s of s16le whose left
    channel sat at +7383 counts and the right at -5278 (range ~1400, zero crossings ≈ 1), i.e.
    **-13 dBFS of DC**. Everything downstream behaved exactly as if a record were playing: the
    `audio above gate` share stayed high, Shazam was asked every 30 s ("Heard audio (-14 dBFS) but
    Shazam did not recognise it"), the state never cleared, and the rip recorded the offset, which
    plays as silence. The other USB input (CSCTEK) meanwhile returned literal zeros. Since 0.11.11
    `remove_dc()` subtracts the chunk mean before the level, the rip and the tap: skipped below
    `DC_FLOOR` (24 counts), 1.1 ms per 100 ms chunk when it does run, and it logs **once** as
    "Capture carries a DC offset of N counts; a disconnected or unpowered input looks exactly
    like this" so the symptom points at the wiring instead of at Shazam. Note what this does *not*
    fix: a source with no signal is still no signal — the leads, the phono stage's power and its
    LINE/PHONO switch, and the tonearm being down are still the things to check.

25. **A Cast receiver draws text and video and nothing else, so the sleeve has to be in the
26. **Listening is a set of reasons, not one switch, and a source list cannot be a dropdown.**
    `apply_gate()` used to pick one authority - the `input_boolean.activity_turntable` when its
    state was known, the web switch otherwise - so a cast, a radio listener or a rip could not
    hold the capture open, and the page's Listen button was disabled (409 at the endpoint) the
    moment an entity owned the gate. `gate["reasons"]` now lists *why* the capture is open: the
    activity switch, the web switch (only when no entity answers), the listen button, a running
    cast, a stream listener and a rip in progress. The loop refreshes `cast`, `stream` and `rip`
    every iteration and the button's own reason expires after `silence_clear_seconds` of
    nothing playing **unless** the boolean is on - that is the "keep listening" switch. The
    page shows the list, which is the only way to tell a closed gate from a stalled capture.
    Two more things came with it. A microphone always hears the room, so its floor is real; a
    line input is silent when the record is (and a DC offset when unplugged), so learning a
    floor from it only teaches the gate to ignore the music - `input_type: line` skips
    calibration entirely, and `auto` calls a `.monitor` source line and everything else a
    microphone. And PulseAudio's source list cannot be a schema dropdown (the options form is
    static), so `describe_sources()` logs every source with its channel count at startup and
    the `source` option's description points at that line: with several capture devices the
    auto-pick was never stable, and the log is where the value comes from. It is deliberately
    not shown in the web UI - the input is configuration, not something to change mid-record.


    frames.** Proved on the live box with a diagnostic card carrying four images at once (a
    relative path, an absolute `https://` path, a third-party logo and the dynamic artwork URL):
    **none** of them appeared, while the markdown text in the same card rendered. CSS
    `background-image` on `ha-card::before`, `content: url(...)` and plain `<img>` all fail the
    same way. That is why 0.11.16 composites the picture in the add-on (`VideoCast` +
    `cast_server`, HLS on `CAST_PORT` 8100, published like the radio on 8098) and why the
    dashboard keeps its pill only for phones and browsers. Four things bit during the build:
    - **`overlay`'s `h` is the overlay's own height, `H` is the main input's.** `drawtext` uses
      `h` for the frame it draws on, so `y=h-170` in drawtext and `overlay=48:h-310` read the
      same but are not: the sleeve was placed at `120 - 310 = -190`, i.e. off-screen, and the
      symptom was text rendering perfectly while `YAVG` of the sleeve crop stayed identical
      with a cover and with a blank frame (55.0 vs 55.3). With `overlay=48:H-348` the same crop
      measured 122. Measure a *crop* of a captured frame, not the whole picture, or a missing
      overlay looks like a dark scene.
    - **Port 8097 is Home Assistant itself.** The container refused to start with `failed to
      bind host port 0.0.0.0:8097/tcp: address already in use` and `curl` on that port answered
      `Server: Python/3.14 aiohttp/3.14.4` — core, not another add-on. `netstat -ltn` on the host
      showed 8081, 8094-8097, 8099, 8123, 8554, 8555, 8686, 8883, 8884, 8927, 8989 all taken;
      8100 is the cast picture's port. Check before picking one.
    - **`CAST_DIR / name` is not `CAST_DIR / "cast" + name`.** A route `"/cast{name}"` consumes
      the `cast` prefix, so the handler looked for `/dev/shm/vinyl-ear-cast/7.ts` and answered
      404 while the segment sat beside it as `cast7.ts`. The 404 body is 14 bytes, which reads
      like a truncated segment when you `curl -o` it.
    - **A "wanted path" sentinel must not equal the idle value.** The feeder compared the cover
      path against its last one, both starting `""`, so on an idle add-on it never sent a single
      frame; ffmpeg then waits for ever on its image input, writes no playlist, and the endpoint
      answers `503 playlist not ready`. `path = None` fixes it. `-loglevel error` with
      `stderr=DEVNULL` hid this completely - capture stderr when a pipeline "starts" and
      produces nothing.
    Also worth knowing: the last segment in a live playlist is the one still being written, so
    probing it gives a 0-byte/short file - use the *first* `.ts` entry; the composite measures
    h264 Constrained Baseline 1920x1080 at about 5.6 Mbit/s and 96 % of one core while a TV is
    watching, and the picture is `camera → drawtext(line1) → drawtext(line2) → overlay(sleeve)`
    with both text files read `reload=1` and the sleeve pushed in every 0.2 s, so a new cover
    lands without restarting the encoder. The stand-in frame must be *really* transparent:
    `color=c=black@0.0` writes **rgb24** and painted an opaque black square where the sleeve
    goes (`alphaextract` measured 255); `format=rgba,geq=r=0:g=0:b=0:a=0` gives alpha 0, and the
    image input is forced through `format=rgba` so a cover and the stand-in keep one pixel
    format.




27. **A cast that shows nothing has three possible owners, and only one of them is the transport.**
    The order to check is *source → composite → transport*, cheapest first, and it is easy to spend
    an evening on the third while the first is unplugged. Concretely, on this box:

    ```bash
    ls /dev/video*                                        # nothing at all? not busy — absent
    sudo lsusb                                            # is the camera on the bus?
    curl -s -o /dev/null -w '%{http_code} %{size_download}\n' \
         'http://127.0.0.1:1984/api/frame.jpeg?src=Turntable'   # 200 <bytes>, not 200 0
    ```

    A webcam whose `/dev/videoN` is missing from the *host* is not held by PulseAudio or go2rtc —
    it has dropped off USB (hub, power blip, unplugged), and `lsusb` will simply not list it while
    the audio interfaces beside it are still there. go2rtc answers `200` with **0 bytes** from
    `/api/frame.jpeg` and `404 Not Found` to RTSP `DESCRIBE` for a stream it still *lists* in
    `/api/streams`, so the stream looks configured and is not producing; ffmpeg then exits at once,
    which in the add-on's log reads as a picture stream that started and ended in 0.1 s. Since
    0.11.31 `/cast.ts` keeps the last lines of ffmpeg's stderr and logs them when it sent no bytes
    ("Cast picture produced nothing … ffmpeg said: …"), so the reason is in the log rather than
    inferred. Do not judge any cast transport until step three of that list returns a real frame.

    What a *failing* camera looks like in `dmesg`, as opposed to an absent one, matters because
    two webcams on this box have now died the same way and it is tempting to call that a pattern
    of dead cameras:

    ```
    usb 1-3: new full-speed USB device number 18 using xhci_hcd
    usb 1-3: Device not responding to setup address.
    usb 1-3: device not accepting address 18, error -71
    ```

    A dead camera leaves the bus *silent* — no `new … device` line at all. This one is talking: it
    powered up enough to assert the D+ pull-up, so the chip is alive, and then fails
    `GET_DESCRIPTOR` with `-71` (EPROTO) when it has to run. `new full-speed` is the second tell —
    a 1080p UVC camera chirps for high-speed (480 Mbit/s) and must not settle at 12 Mbit/s, so the
    pair is marginal exactly at the handshake. That is power or signal, not firmware: a sagging 5 V
    from the port, a charge-only or damaged cable, or a camera that has been cooked by running
    1080p30 at gain 32 under a 470 lm lamp in a closed cupboard. Cheap USB sound cards on the same
    bus show the same 5 V sensitivity (one dropped off `lsusb` and came back as a new device
    number). Separate the cases with a *powered* source: a USB 3.0 port (900 mA against USB 2.0's
    500) or a self-powered hub, which is also the cheapest proof that the port, not the camera, is
    the thing that died.

    On 2026-12-06 that was settled the other way: the camera was moved to a *front* port with
    everything else unplugged, and it kept the identical signature on the new port — `usb 1-1: new
    full-speed USB device number 23` then `Device not responding to setup address` — so the fault
    travels with the camera (or with its cable, which travels with it), not with the port and not
    with the power budget. Two webcams on this box have now gone this way. Also: `dmesg` here is
    **BusyBox**, which has no `-w`, so "watch it as you plug it in" means polling `sudo dmesg | grep
    'usb [12]-' | tail` — a `dmesg -w` in the background writes nothing but its own usage error,
    which reads exactly like a port that saw no event at all.

    **The Cast button answered 500 and the TV was never actually asked to play (0.11.32).** A
    `NameError: name 'source' is not defined` in `VideoCast.start()` — the log line kept a
    variable that only exists inside `cast_inputs()` — raised out of the handler, so aiohttp
    returned its "500 Internal Server Error / Server got itself in trouble" body and
    `play_cast()` never ran. The page showed the pipeline as running and "sending video" the
    whole time, because the *composite* was fine; only the hand-off to Home Assistant was dead.
    `pyflakes` on the file finds this class of bug in a second and nothing else — worth running
    before every rebuild, since there are no tests:

    ```bash
    sudo docker exec -i app_local_vinyl_ear sh -c 'cat > /tmp/mut.py' < vinyl_ear/app/main.py
    sudo docker exec app_local_vinyl_ear sh -c 'pip install -q pyflakes; python -m pyflakes /tmp/mut.py'
    ```

    Once it did run, **a bare `.ts` is fetched and dropped**: the receiver connected to
    `/cast.ts`, took 1.2 MB (about eight seconds), hung up, and the log said "Cast picture
    stream ended after 1.2 MB". Twice, consistently. Handing it `/cast.m3u8` instead works —
    the receiver then polls the playlist every ~1.5 s and pulls segments for as long as you
    leave it. So the page's `castUrls()` points `video` at the playlist (`api_cast` already
    picks `application/x-mpegurl` from the suffix), and `/cast.ts` stays only as a single-TS
    fallback for VLC.

    The composite then had two ways to starve, both of which show up as a *healthy* process,
    a live server and an empty `CAST_DIR`:

    - **`start()` never created `CAST_DIR`.** `/dev/shm` is per container, so the first cast
      after a rebuild ran with no directory: the `subprocess.run` that writes `blank.png`
      failed silently, ffmpeg could not open `cast0.ts`, and `_feed` died on
      `blank.read_bytes()` raising `FileNotFoundError` — inside its own `except OSError`
      handler, so the task vanished without a word and never fed the encoder again. `start()`
      now calls `ensure_blank()` (which makes the directory), and both feeders survive a
      missing stand-in instead of dying (`feed_covers` for the per-listener ffmpeg had the
      same shape).
    - **An empty cover could stop the feed for ever.** `if data:` skipped the write when a
      cover read came back empty, and because `wanted` had already been stored the loop never
      tried again. Both feeders now always write, falling back to the transparent stand-in.

    Segments are also written with `-hls_flags delete_segments+temp_file`, and `/cast{name}`
    waits up to 3 s for a segment to be renamed into place, so a receiver that asks for the
    next one a moment early is not handed a stub.

    **A pipeline can be alive, be fed, and still produce nothing.** Measured live: ffmpeg
    with `wchar: 0` after twenty minutes, `rchar` growing (the feeder was fine), CPU time
    frozen, and `cat /proc/<pid>/wchan` = `anon_pipe_read` — while go2rtc showed **0
    consumers** for the stream. Its RTSP consumer had been dropped (anything that asks go2rtc
    for a frame, including a diagnostic `curl /api/frame.jpeg`, can re-create the producer and
    disconnect the old consumer), and ffmpeg has no way to notice: `-reconnect`,
    `-reconnect_streamed` and `-rw_timeout` are all **"Option not found"** for an rtsp input in
    this image, and passing them makes ffmpeg exit at once. So the picture is supervised in
    the add-on instead: if `cast.m3u8` has not moved for `CAST_STALL_SECONDS` (20 s) while the
    process is alive, it logs *"Cast picture wrote nothing for 20s (ffmpeg alive, playlist
    frozen) — restarting it"*, stops and restarts the pipeline. Verified by `SIGSTOP`-ping
    ffmpeg: the warning and the restart appear 21 s later and segments roll again. Before
    that, the receiver sat on "buffering" for ever against an empty playlist — the handler
    answers with a 49-byte stub when there is nothing to serve, which a player treats as "wait",
    not "error".

    Two things make the restart survivable, and both were learned the hard way. Segments are
    numbered from **epoch** (`-hls_start_number_source epoch`), so a restarted playlist moves
    MEDIA-SEQUENCE *forward* instead of rewinding to `cast0.ts` — a receiver that is already
    playing then keeps following the playlist rather than waiting for a number that will not
    come round again. And a receiver that has lost its place does **not** resume by itself (the
    Chromecast here polled the new playlist every 2 s and fetched no segments for minutes), so
    `VideoCast` remembers `(target, url, content type)` of the last cast it made and the
    watchdog repeats that `play_media` after the restart: verified end to end — freeze ffmpeg,
    warning at 20 s, restart, "Casting … to media_player.lounge_tv_cast" a moment later, and the
    television pulling 22 segments in 45 s again. A cast made **outside** the add-on (the
    Node-RED `media_player.play_media` node) cannot be repeated that way — the add-on never
    learns its target — so that one needs the flow to fire again after a stall.

    **The receiver plays 18-28 s of a sliding live playlist and then stops.** Measured repeatedly on
    the lounge TV (a `CrKey` Default Media Receiver whose browser says Chrome 92): it fetches a
    burst of segments, `media_position` climbs to about 18 s, then it polls `cast.m3u8` every 2 s
    for ever and asks for no more segments, while the state stays `buffering`. The stream is not
    at fault — the same playlist plays 60 s clean through `ffmpeg -i http://127.0.0.1:8100/cast.m3u8
    -t 60 -f null -` with no warnings, every segment is complete, `EXTINF` is a clean 2.000000,
    `TARGETDURATION:2`, and ffmpeg writes exactly one segment every 2 s. Nor is it bandwidth: the
    bursts arrive at tens of Mbit/s. What fits the evidence is that this HLS client does not
    handle a playlist whose window *slides* (segments leaving the front as new ones arrive), and
    treats it as the end of the media. Everything tried around it failed: a 20-segment window
    (worse), 720p at 3 Mbit/s with 1 s segments (never got past 2 s), an audio track in the
    composite (`mode: both` — position never moved), `camera.play_stream` (Home Assistant's own
    HLS answered 404 and the cast integration refused the signed URL as being "from internal_url").
    A `/cast.ts` single-TS fallback is dropped by the same receiver after about 1.2 MB. The next
    **Fragmented MP4 fixed it (0.11.48).** `/cast.mp4` is the same composite through the
    same one-ffmpeg-per-listener handler, only muxed as `-f mp4 -movflags
    empty_moov+default_base_moof+frag_keyframe -frag_duration 1000000` (`cast_stream_tail()`);
    `/cast.ts` stays for VLC, `/cast.m3u8` for players that want a playlist, and the page's
    Cast button, `api_cast` and the stall watchdog all take their content type from
    `cast_content_type()`. Measured on the television: `media_position` 10.8 s to 36.1 s to
    67.9 s with no gap and the state `playing` throughout, where HLS died at 18-28 s, and
    ffmpeg on the same URL decodes 20 s with no warnings. So this television no longer needs
    the dashboard cast to show the picture.
    Latency is the receiver's buffer, not the encoder: fragments are half a second with
    `-flush_packets 1` and a 0.5 s GOP (`-g 15`), which is everything ffmpeg holds back, and
    the rest is the Default Media Receiver sitting several seconds behind — it reports a
    `media_duration` that grows with what it has buffered, which is also why it draws its
    own progress/timer overlay. There is no cast option to hide that overlay; casting the
    *dashboard* instead avoids it, because the tile there is an iframe (see below).



    **Do not trust aiohttp's access log for the size of a segment.** Every segment request from
    the receiver logged as `200 276` while `curl -w '%{size_download}'` on the same URL got
    1.3 MB: the logger prints a small tail-ish length, not the body, for `FileResponse`. That
    cost an hour of chasing a truncated-segment theory that was not there. Measure bytes with
    curl, and confirm what is *in* the picture by pulling a segment and extracting a frame.

28. **A "Configuration error" pill with no message is the frontend, not the backend — and
    `custom:webrtc-camera` does not survive a Home Assistant upgrade.** After HA 2026.12.1 the
    turntable tile rendered as HA's error card (an `ha-alert` reading only "Configuration
    error"; recent frontends no longer print the exception text, so the message is only in the
    browser console). Every server-side check passed: the go2rtc stream had a producer, the
    API answered, `go2rtc.yaml` parsed with `streams: [Turntable]`, the integration was set up
    and `/webrtc/webrtc-camera.js` was served as `application/javascript`, and the card's
    stored config was the documented `{type: custom:webrtc-camera, url: Turntable, style: …}`.
    The mismatch is the custom card: the WebRTC integration here is **v3.7.0**, and its card
    throws under the 2026.12 frontend. The same upgrade removed the Cast integration's
    `remote.*` entities, so the remote cards' `remote.lounge_chromecast_2` tap actions (16 of
    them) point at an entity that no longer exists — harmless until tapped.

    The fix is to stop using a custom card for the picture. In 2026.12 the **`generic` camera
    platform is UI-only**: `camera: - platform: generic` in `configuration.yaml` fails with
    *"The generic platform for the camera integration does not support platform setup, please
    remove it from your config"*, and no entity appears. Create the entry through the config
    flow instead — the supervisor token reaches core's REST API from inside the add-on:

    ```python
    POST /api/config/config_entries/flow  {"handler": "generic", "show_advanced_options": true}
    POST /api/config/config_entries/flow/<flow_id>  {"stream_source": "rtsp://127.0.0.1:8554/Turntable",
                                                     "still_image_url": "http://127.0.0.1:1984/api/frame.jpeg?src=Turntable",
                                                     "advanced": {"framerate": 30, "verify_ssl": False}}
    POST /api/config/config_entries/flow/<flow_id>  {"confirmed_ok": true}
    ```

    Two traps. The flow offers **no name field**, so the entry (and therefore the entity) is
    named after the URL host — `camera.127_0_0_1`. There is **no REST endpoint for the entity
    registry** (`/api/config/entity_registry/...` 404s and the update verb 405s) and the
    supervisor token cannot open the frontend websocket, so renaming means editing
    `core.entity_registry` and the entry title in `core.config_entries` **with Home Assistant
    stopped** — and the integration rewrites `original_name` from the entry on every setup, so
    a rename has to be `name` on the entity, not `original_name`. Then the tile is a stock
    card, which also renders on a Cast receiver and on old browsers:

    ```yaml
    type: camera
    entity: camera.turntable
    camera_view: live      # CameraEntityFeature.STREAM; still comes from go2rtc's frame.jpeg
    ```

    Verify without a browser: `GET /api/camera_proxy/camera.turntable` through
    `http://supervisor/core/api` must answer `200 image/jpeg` with real bytes, and
    `supported_features` must include 2.

    That stock card then *also* rendered as the same blank "Configuration error" on the client
    the panel is actually read on, so the tile is not a camera card at all any more: it is a
    **markdown card** holding
    `<img src="http://<home-assistant>:8100/still.jpg?t={{ now().timestamp() | int }}">`.
    Markdown is
    provable on that screen — the sleeve card beside it is markdown — while every card that
    pulls the camera/stream machinery is not. The `?t=` stamp is what makes the browser refetch
    (`/cast*` answers `no-store`, and a fixed URL is fetched once and then never again),
    and a
    template that uses `now()` is re-rendered by Home Assistant once a minute, so the still
    follows the room. It is a still, not video, and that is the trade: live video in a dashboard
    needs a current browser, and the TV's is Chrome 92 (`… Chrome/92.0.4515.0 … CrKey/1.56 …` in
    the add-on's own log). The live picture on the TV comes from the composite cast, which is
    the whole reason the composite exists.
    Inline CSS in that markdown is *not* honoured on the client that renders it: an
    `aspect-ratio:1/1;object-fit:cover` image came out as the plain 16:9 frame with bars under
    it in the taller card (the 1080x1080 tile, the sleeve beside it, and a card_mod
    `aspect-ratio` made no difference to the picture). So the crop is done server-side
    instead: `/still.jpg` centre-crops the frame with ffmpeg (`crop=min(iw\,ih):min(iw\,ih)`
    in `square_frame()`) and serves a **square 1080x1080 JPEG**, which cannot be styled away —
    the card takes the picture's own proportions, exactly like the sleeve. card_mod is kept
    only to drop the card's padding (`padding: 0 !important; overflow: hidden`).
    `object-position` no longer exists; if the square crop ever takes too much of the tonearm,
    the crop offset in `square_frame()` is the knob.

    A still is not what a turntable panel wants, so 0.11.52 puts live video there instead:
    the tile is an **iframe** on `http://<home-assistant>:8100/embed`, a bare page whose
    `<video>` plays the same `/cast.mp4` the television plays and crops it with
    `object-fit: cover` to fill the box it is given. That is the one way to get a live
    picture in front of a client that will not render Home Assistant's camera cards, and it
    also sidesteps the receiver's own progress overlay, because a dashboard cast has no
    media UI. `aspect_ratio: 100%` keeps the tile square beside the sleeve; if the iframe
    card ever renders as a blank box on that client, the square `/still.jpg` markdown tile
    is the fallback.

    There is also a **`Turntable` panel view** (`type: panel`, one markdown card, mirrored in
    `lovelace/turntable-panel-view.yaml`). Casting a *view* (`cast.show_lovelace_view`, view_path
    `turntable`) puts what is playing on the television with no media UI at all - no progress
    bar, no timer, no title pill. It is a **vertical-stack of two cards**: the text block first
    — artist - title on one line, album · year under it, centred, and nothing when nothing is
    known — and under it an `iframe` on `/embed?rtc=1`, go2rtc's own player, held at
    `calc(100vh - 160px)` so a 16:9 picture fills the rest of the viewport. A `panel` view takes
    **exactly one card**: two cards under `cards:` is not a stack, it is the frontend's "This
    view contains more than one card, but a panel view can only show 1 card" banner, which is
    how the first version of this arrived. The artwork card is deliberately not part of it (a
    sleeve that does not load is worse than none), and the composite video is not either:
    a `/cast.mp4` on this television drops out after a few minutes and lags by the receiver's
    own buffer, which is why the RTC player is used instead — WebRTC is about a second behind
    and the add-on encodes nothing for it. The Lounge Remote view keeps the live camera tile
    for phones and browsers.
    `/embed` takes two query flags, and the panel tile uses the first.
    `?rtc=1` frames **go2rtc's own player** (`stream.html?src=<device>`) with the frame held at
    the box's height and pulled out sideways, so a 16:9 picture fills a square tile instead of
    letterboxing, and the add-on does no encoding at all for that view. `?plain=1` is the
    fallback: `/plain.mp4` is the same fragmented MP4 as `/cast.mp4` with a graph of one input
    (no sleeve, no burned-in text), for a client where go2rtc's player will not run.
    The composite's text belongs to a fullscreen cast, not to a panel tile: the card above the
    tile already names the artist and album, and the square crop eats text drawn at the bottom
    left ("the track name is cropped, and redundant"). So the tile is camera-only.

29. **A rip slept when the tape was empty, and that throttled the whole capture.** With the new
    stereo 48 kHz line input the rip came back "a bit quiet and stuttering" and the WAV grew at
    **127 kB/s instead of 192** — a third of the audio had never been recorded. `rip_worker()`
    waited with `await asyncio.sleep(RIP_POLL_SECONDS)` (0.5 s) every time `tape.get_nowait()`
    raised `QueueEmpty`, so in each 0.5 s cycle the reader could only put the 8 chunks the tape
    holds before `tape.put()` blocked it; `parec`'s pipe then filled and PulseAudio overran,
    dropping the rest. A "chunk" here is one `read()` of `parec`'s output — about 8 KiB, 43 ms of
    48 kHz stereo — and *not* `CHUNK_SECONDS`, so `RIP_QUEUE_CHUNKS = 8` was 0.34 s, not the two
    seconds its comment claimed. Only a source that needs more than 128 kB/s ever noticed:
    mono 44.1 kHz wants 88, which is why the microphone never showed it. Now the worker waits
    *on the tape* (`asyncio.wait_for(tape.get(), RIP_POLL_SECONDS)`, which still serves STOP and
    the time limit when nothing is arriving) and the tape holds 64 chunks (about 0.5 MB).
    Proved both ways without a turntable, in the add-on's own image: a standalone replica of the
    pipeline with tape(8)+`sleep(0.5)` delivered 127,799 B/s and showed the tape permanently at
    its limit; tape(8)+`wait_for` 190,950 B/s and an empty tape. Live, the same rip measured
    127,416 B/s before and 191,434 B/s after, and `rip.seconds` then advanced 1:1 with the clock.
    Two lessons for the next "is the card at fault?" question: a bare `parec` on the *same*
    source delivered 190,406 B/s while the add-on managed 127,416, which is what put the blame
    on the add-on; and the reader's own consumption is in `/proc/<parec pid>/io` (`wchar`), so
    it can be watched without touching the code. `pip install py-spy` in the container and
    `py-spy dump --pid 1` shows every thread idle in `epoll` when the reader is parked on a
    queue — which is the signature of this, not of a stalled card (gotcha 19).


30. **A stream encoder can be alive, fed, and producing nothing — and a receiver outlives a stopped
    cast.** Two symptoms on the same evening, both of which looked healthy from inside the code.
    - **The radio stream.** `StreamEncoder` said `running: true` with two clients, yet a listener
      read *nothing*, and clients kept joining and going away every ~40 s. The stream's ffmpeg was
      in `anon_pipe_read` with frozen CPU time — waiting on stdin that never came — while `parec`
      itself was fine. `push()` drops silently when the feed queue is full and `_feed_encoder` /
      `_read_encoder` caught `OSError` with a bare `pass`, so a dead feeder was invisible; the
      listener handler also counts the client before `start()`, so `clients` never reached 0 and
      the reaper never recycled it. 0.11.59 counts drops in `push()`
      (`status["stream"]["dropped"]`, the page's `dropped` row), logs why a feeder stopped instead
      of swallowing it, and a watchdog in `stream_server`'s 2 s loop restarts the encoder when
      `encoder.audio.end` has not moved for `STREAM_STALL_SECONDS` (6 s) with listeners attached.
      It has to honour `started_at` as a grace period: without it a fresh encoder trips the check
      on the first pass, because the buffer only starts moving once ffmpeg has produced something.
      Verified by `SIGSTOP`-ping the stream's ffmpeg: one warning ("Stream produced nothing for 6s
      with 1 listener(s) attached (ffmpeg alive, buffer frozen) — restarting it"), a new pid, and
      the *existing* listener resumed without reconnecting. Read `dropped` before blaming the
      client for a chirp: a seam is the only thing a listener hears that the capture never had.
    - **Seven listeners with one tab open.** `clients` was an arithmetic total: the handler
      added one after `prepare()` and subtracted one in its `finally`. A handler whose client
      had closed its tab is only noticed on the *next write*, so a stream that is producing
      nothing never noticed, never decremented — and because the reaper only stops the encoder
      at zero, the leak also kept it alive. Every reload added one. 0.11.63 counts *tokens*
      (`clients` is `len(self.listeners)`, added by `add_listener()` and discarded by
      `remove_listener()`, so a double exit cannot drift), and a listener that has had no audio
      for `STREAM_QUIET_DROP_SECONDS` (30 s) is closed, checked on a
      `STREAM_LISTENER_WAIT_SECONDS` (5 s) read timeout. Proved in the add-on: three connections
      open → 3, closed → 0, one abandoned without reading → 1, closed → 0.
    - **Cast Stop.** `cast.stop(pause=True)` turned the encoder off but never told the receiver,
      which keeps the media it was handed and goes back to the URL for ever — the television sat
      on "buffering" while the pipeline was already off, which is exactly what "the Stop button
      does nothing" looks like from the sofa. `stop_cast()` now posts `media_player/media_stop` to
      that device (the target comes from `cast.last_cast`, which exists for the stall watchdog),
      `api_cast` forgets `last_cast` on a stop, and the page enables Stop while a cast is
      *remembered* (`cast.casting`) rather than only while the pipeline runs. Proved on the
      bedroom TV: `buffering` before, `idle` after `{"cast": "stopped", "device_stopped": true}`.
    - **What is not ours.** On this bedroom TV (`app_id CC1AD845`, Default Media Receiver) *every*
      live variant stalled at 2–3 s of media: `/cast.mp4` with h264+aac, the same URL video-only,
      and `/cast.m3u8` (which got to 17.9 s), while `ffprobe` on a grabbed fragment showed both
      tracks starting at 0 and the server was still writing to the TV's socket. The lounge TV plays
      the identical `/cast.mp4` for minutes. Treat "buffering" there as the receiver or its link,
      not the pipeline: watch `media_position` for a minute through `/core/api/states`, and check
      the TV's *other* entities — `bedroom_tv_2` was `on` with app
      `com.google.android.apps.tv.dreamx`, i.e. the set was sitting in ambient mode.




31. **The cast picture pushes ~6.6 Mbit/s of 1080p, and a Wi-Fi receiver that gives up on it
    leaves its encoder running.** Asked "what bitrate are we pushing": `-b:v 5M -maxrate 6M
    -bufsize 5M`, `libx264 -preset ultrafast -tune zerolatency -g 15`, plus AAC 192k when the
    cast carries audio. That is the persistent HLS composite and every per-listener
    `/cast.mp4`, and it measures 1.5-1.7 MB per 2 s segment — **~6.6 Mbit/s**, which the wired
    lounge TV takes and the Wi-Fi bedroom TV does not (it pulls a 2.5 s buffer and sits on
    "buffering", `media_position` 0.24 for ever). Since 0.11.64 both streams take an optional
    `?q=` height: `1080` (default, and what the page and every existing caller get), `720`
    (~2.5 Mbit/s) and `480` (~1 Mbit/s), which append `scale=-2:<h>` to the composite graph and
    use `veryfast` rather than `ultrafast -tune zerolatency`. The sleeve and both text lines are
    already composited, so they come down with the picture. It is a query parameter saved as the `cast_quality` setting (in
    `/data/rip-settings.json`, beside `cast_mode`): the page's **picture** dropdown appends it
    to the URL it casts, and a flow that names its own cast URL — the Node-RED one here —
    simply appends `?q=720` to it, so only the television that needs less asks for less. Measured in the add-on's own image against the
    live stream: 1280x720 at 2.56 Mbit/s, 854x480 at 1.02, 1920x1080 at 5.78.
    Two traps came with it. `cast_content_type()` matched the raw URL, so
    `/cast.mp4?q=720` was announced to the receiver as `application/x-mpegurl` and the
    television read a few seconds of it and gave up — "720p and 480p never start" — so the
    suffix is now taken from the path and the query ignored. And `api_cast()` started the
    composite for *every* cast, including the per-listener `/cast.mp4`/`/cast.ts`, which are
    served by their own ffmpeg: one viewer meant two 1080p encodes (194 % of a core against
    128 % with only the listener) and a picture that stutters. The composite is now started
    only when the URL is a playlist, and the page's pipeline row says `per player` for the
    per-listener case.
    **Anything that casts on its own must name `/cast.mp4` with `media_content_type:
    video/mp4`.** The Node-RED flow here still had `media_content_id:
    http://<home-assistant>:8100/cast.m3u8`, `media_content_type: application/x-mpegurl`, and
    that is the transport this receiver plays three seconds of and then sits on (`playing`,
    `media_position` frozen at 3.3 s for as long as you watch it) — while the identical
    `/cast.mp4` plays. A `?q=720` belongs on the id with the type still `video/mp4`: the
    add-on's own suffix test cannot help a `play_media` made outside it, so the type is the
    caller's business.
    The other half of that evening: `/cast.mp4` is one ffmpeg per listener, and the handler
    only noticed a dead client when `response.write` raised, so a receiver that stopped reading
    (or an RTSP consumer go2rtc had dropped, which leaves ffmpeg in `nanosleep` for ever) pinned
    a full 1080p decode+encode *and* its task indefinitely — two of them, `wchar` in
    `/proc/<pid>/io` frozen at 7.8 MB and 12.9 MB, one in `anon_pipe_write` and one in
    `nanosleep`, while the composite's segments kept rolling. `live_picture` now wraps the read
    and the write in `asyncio.wait_for(…, CAST_LISTENER_STALL_SECONDS)` (10 s) and ends the
    stream with a warning, so that leak is bounded and says so in the log. Quick checks:
    `ls -l /dev/shm/vinyl-ear-cast` gives the segment sizes (1.5 MB per 2 s is 6 Mbit/s), and a
    frozen `wchar` on a live `/cast.mp4` ffmpeg is a dead listener, not a quiet room.

    **The real cause of "buffering" on both televisions was go2rtc, not the bitrate
    (0.11.69).** The lounge TV is wired and buffered too, so bandwidth was never it: the
    composite is a single ffmpeg (camera → h264 + sleeve + text) fed over RTSP by go2rtc,
    and go2rtc stops a source's producer when its last consumer leaves and starts a new one
    for the next. The connection that triggers that can sit with no frames, and ffmpeg has
    no way to notice (no `-reconnect` for an rtsp input in this image), so the whole
    pipeline goes silent until the watchdog restarts it. Two fingerprints prove it and both
    are cheap to look for:

    - `docker exec app_a889bffc_go2rtc sh -c 'grep -l ffmpeg /proc/[0-9]*/comm'` — a *new*
      `ffmpeg -f v4l2 … /dev/video0` in the go2rtc container whose age is minutes, while
      the one before it has gone, is a producer re-create. Here one appeared at exactly the
      second the dashboard tile was opened.
    - `GET /api/streams` on go2rtc (port 1984) lists a stream's producers and consumers; the
      add-on's composite is the `rtsp` consumer with `Lavf…` as its user agent, so anything
      else in that list is what provoked the churn.

    What actually provoked it was our own dashboard: the Lounge Remote view's tile is an
    `iframe` on `/embed?rtc=1`, i.e. go2rtc's *own player*, a second consumer of the same
    stream. That tile is now `/embed?plain=1&q=480` (the add-on's camera-only MP4, 854x480,
    ~1 Mbit/s, one encode per open tile) and `/embed` forwards `q` to whatever it frames, so
    browsers never touch go2rtc again. Three more things came out of the same evening:

    - the stall window was 20 s, which is 20 s of "buffering" per freeze: it is now
      `CAST_STALL_SECONDS` 5 s (poll 2 s), still guarded by `CAST_START_GRACE_SECONDS` 25 s
      so a pipeline that has only just been spawned — 5-7 s to first segment, up to 18 s
      while go2rtc starts its producer — is not mistaken for a freeze and restarted in a
      loop. The grace resets the stall clock rather than skipping the whole check, so a
      freeze in a *running* pipeline is still caught in 5 s.
    - `VideoCast.start()` now calls `warm_source()` first: one `/api/frame.jpeg?src=<name>`
      to go2rtc, which is what makes the producer start, done while there is no pipeline to
      starve. Before that, the *first* pipeline after every add-on restart produced nothing
      for the whole grace and only the watchdog's restart worked (two for two, at 18:45:07
      and 18:47:25). After it: zero "wrote nothing" over the first minute of a fresh boot.
    - `/embed`'s cache-buster was a hard-coded `?t=`, which on top of `?q=480` produced
      `/plain.mp4?q=480?t=…` — a query of `q=480?t=…`, i.e. an unparseable height that fell
      back to 1080p. `embed_page()` now chooses `&` or `?` (`{sep}`); check the served page's
      `<video src>` and the restart line when a tile's picture is more expensive than asked.




## Ripping

`RipRecorder` + `rip_worker()` write WAV as the chunks arrive (a `wave` handle, patched on
close) and encode to FLAC with ffmpeg at stop, deleting the WAV on success and keeping it
with a warning when the encode fails — a failed encode must never lose the side. Rip state
lives on `vinyl_ear/<device>/rip` (progress JSON) and `.../rip/state` (`ON`/`OFF`, retained),
and the switch entity drives `.../rip/set`. `rip_max_minutes` bounds a forgotten switch.
Files land in `rip_dir`, `/share/vinyl-rips` by default, which is why the manifest now maps
`share:rw`.

### Where the web settings live (0.10.0, extended 0.11.0 and 0.11.40)

The rip knobs are **not add-on options**: they are edited in the web UI (`PATCH /api/settings`)
and kept in `SETTINGS_FILE` (`/data/rip-settings.json` — the name is historical), because the
supervisor only writes options at a restart and that is the wrong shape for a switch you flip
while a record plays. **"What to cast" (`cast_mode`) moved here too in 0.11.40**, for the same
reason: it is a "what do you feel like watching" choice, not an installation detail. The
Casting panel's `sending` dropdown saves it, `api_cast` saves whatever `mode` a caller passes,
and `VideoCast.start()` builds the pipeline from it — the Node-RED automation never needs it
because it names the stream in its own action data. The old `cast_mode` option is gone from
`config.yaml`; an install that had it set to something other than `video` has to pick once in
the page, because the supervisor prunes the key before the add-on can read it.
The Casting panel's `picture` dropdown saves `cast_quality` (`1080`/`720`/`480`, default
`1080`) in the same file for the same reason: it is what the cast picture is encoded at, and
a Wi-Fi receiver needs a smaller one — see gotcha 31.
`Config` is therefore *not* frozen — every task holds the same object and `apply_settings()`
mutates its fields, so the next decision (the auto-rip block, the next `recorder.start()`, the
next split) sees the new value immediately; only the file write is blocking, hence the
`asyncio.to_thread`. `load_settings()` overlays the file on the options at startup and, when
the file is missing (first run on this version), seeds it from whatever the add-on options say —
so an upgrade keeps the settings it had. The old `rip_*` keys have been removed from
`config.yaml`; the supervisor prunes them from `/data/options.json` (it logs a warning about an
option outside the schema until it does). 0.11.0 added `rip_auto_start`, `rip_auto_stop` and
`rip_trim` to the file: `load_settings()` maps a saved `rip_auto` onto both halves when the
new keys are absent, so an upgrade keeps whatever it meant, while `load_config()` keeps the same
fallback for a `/data/options.json` written by 0.10.x.

### Auto-rip, gain, trimming and splitting (0.8.0, split up in 0.11.0)

Four things sit on top of that, and each has one owner so there is no second opinion:

- **Auto-rip lives in `run()`**, not in the worker, because `run()` is what knows the gate,
  the chunk levels and `segment_started_at`. Since 0.11.0 it is two settings, `rip_auto_start`
  (off by default — a side is normally started by hand before the needle drops) and
  `rip_auto_stop` (on by default), both fed through the same `commands` queue the switch and the
  web UI use, so the worker still decides how to record. Stop needs
  `cfg.rip_auto_stop_seconds` of quiet *and* `rip_heard_music`, a flag any chunk above the gate
  sets during this rip and a stop clears: without it, pressing Start and then taking a minute to
  brush the record looked exactly like a finished side and the rip killed itself. Start needs
  `AUTO_START_SECONDS` of unbroken sound above the gate, and a start also requires
  `quiet_for <= GATE_HOLD_SECONDS`, i.e. sound *now*, because `segment_started_at` only moves
  when a loud chunk follows a gap — without that test any silence after any music looks like
  "the same uninterrupted stretch has been going for ages" and auto-rip starts recording
  silence. A rip stopped **by hand** sets `auto_hold`, cleared only once the input has been
  quiet for the stop window, so pressing Stop mid-side is not undone by the next chunk of music;
  `AUTO_COMMAND_GUARD_SECONDS` keeps the loop from queueing a command on every chunk while the
  worker catches up. There is no longer an `auto_owned` flag: auto stop applies to a
  hand-started rip too, which is the whole point of splitting the setting.
- **Pre-roll lives in `rip_worker()`**: every chunk goes into a deque holding
  `RIP_PREROLL_SECONDS` of audio (and its peak, so the gain can be planned without rescanning
  the samples). An `AUTO` start writes that ring into the new file first, so the three seconds
  spent deciding lose nothing.
- **Gain** is `calibrate_gain()` plus `pactl`: `get-source-volume` → the percent that puts the
  measured peak at `GAIN_TARGET_DBFS` → `set-source-volume`. It needs the *resolved* source
  name, which is why `rip_worker()` takes `source` as an argument (the `source` option may be
  empty and `find_source()` decided at startup). `change_db` is what the source really moved
  (after clamping), and an auto start scales the pre-roll by `10 ** (change_db / 20)` so the
  side does not jump in level four seconds in. The **Set the gain** button that issues it is
  deliberately *not* in the rip panel (0.11.56): the volume belongs to the capture source, so it
  matters to the listener, the radio stream and a cast as much as to a rip, and it sits beside
  *Listening* in the live panel. It is disabled while a rip writes, when the rip worker is busy,
  and when the gate says nothing is capturing (`status.active === false`), because the
  measurement is taken from the shared tape and both facts decide whether it can be.
- **Splitting prefers the metadata.** `commit()` appends `(recorder.seconds, track)` to
  `RipRecorder.tracks` for every track named while the side recorded, and `stop_rip()` cuts at
  those marks with `split_rip_tracks()`, naming and tagging each piece with a `-c copy` (FLAC and
  WAV both take tags that way, so nothing is re-encoded). A mark is a few seconds late — Shazam
  needs a clip before it answers — so it is moved onto a silence break within `TRACK_SNAP_SECONDS`
  (20 s) when `find_track_gaps()` found one there; a gapless side keeps the raw marks, which is
  the whole point, because gaps cannot find the boundary of a side that never stops. Pieces land
  in `<rip_dir>/<Artist> - <Album>/NN Artist - Title.<suffix>`, the last piece may be shorter
  than `TRACK_MIN_SECONDS` (it is the end of a real track, not run-out), and the whole-side file
  is kept. The gap split below is the fallback for a side that was never identified or that had
  fewer than two tracks named.

- **Splitting** uses the levels the recorder already computes (`RipRecorder.levels`, one peak
  dBFS per chunk, with `chunk_seconds` for the timeline): `find_track_gaps()` puts a cut in the
  middle of every stretch that is `TRACK_GAP_DEPTH_DB` below the side's 90th percentile and
  `TRACK_GAP_SECONDS` long, dropping cuts that would leave a piece under `TRACK_MIN_SECONDS`
  (which also discards lead-in and run-out) or more than `TRACK_MAX_COUNT` of them.
  `split_rip()` then does `ffmpeg -ss … -to … -c copy` per piece in a thread, keeping the
  whole-side file. It runs *after* `finish()` and after the idle report, so a client polling
  for `state == "idle"` can see idle before the tracks appear — tests have to wait for the
  "Split …"/"No track gaps" event, not for idle.
- **Trimming** runs first, in `stop_rip()` after `finish()`, and is the answer to the lead-in a
  hand start always has: `loud_window()` finds the first and last chunk within
  `TRACK_GAP_DEPTH_DB` of the side's 90th percentile, `trim_rip()` re-cuts the file with
  `ffmpeg -ss … -to … -c copy` for a WAV (sample accurate, honest header) and a lossless
  `-c:a flac` re-encode for a FLAC, because a copy keeps the original STREAMINFO and the cut
  file goes on claiming the untrimmed length. It keeps
  `TRIM_LEAD_SECONDS` either side, and `recorder.frames` is set to the trimmed length so the
  re-reported duration matches the file. Nothing to trim (already tight, or a side that never
  rose above the gate) returns `None` and leaves the file alone; the split then works on the
  trimmed level slice with the offset added back to each cut.

## Streaming

`StreamEncoder` + `stream_server()` give the capture a second life as a radio station, on
`STREAM_PORT` (8098), **outside ingress**. That is the whole reason it is a separate server:
Music Assistant is another add-on, so it cannot present Home Assistant's session, and an
ingress URL is not something MA can be given. `ports: 8098/tcp: 8098` is therefore declared in
`config.yaml`, and the server only listens when `stream_enabled` is on. The number lives in
three places that must agree: `STREAM_PORT`, the `ports:`/`ports_description:` entries, and
the URL the page prints (`location.hostname` + `:8098`).

- One ffmpeg per *listening session*: `-f s16le -ar <rate> -ac <channels> -i pipe:0` →
  `codec_args()` → `pipe:1`. `stream_format` picks the codec: `mp3` is
  `libmp3lame -b:a <stream_bitrate>k`, `flac` is `flac -compression_level 5` (lossless, and
  `stream_bitrate` is ignored). It starts on the first connection and is stopped by a reaper
  after `STREAM_IDLE_STOP_SECONDS` with nobody attached, so an armed but unlistened stream
  costs nothing.
- PCM reaches it through the same `tap` the rip uses, but with `push()` — `put_nowait` into a
  `STREAM_QUEUE_CHUNKS` queue that silently drops when full. The capture is shared with Shazam
  and the rip; a slow encoder must never be able to stall it.
- Encoded bytes go into one `StreamBuffer` with absolute offsets, and each listener keeps its
  own offset, so listeners are independent: a slow one misses audio and is dropped once it
  falls off the front of the buffer rather than holding anyone up.
- **ICY metadata** is written per listener, not per stream: `icy-metaint` counts the *audio
  bytes sent to that client*, and every time the count crosses a multiple of `STREAM_METAINT`
  an `icy_block()` follows — `StreamTitle='Artist - Title';`, zero padded, length in 16-byte
  groups. The title is read from `status["track"]` at that moment, so a newly named track
  appears in the next block without any plumbing between `commit()` and the server.
- Both `/stream.mp3` and `/stream.flac` are routed to the same handler, which redirects a
  request for the format that is *not* configured — so a URL pasted into Music Assistant
  months ago still works after a format change.
- The extra endpoints are for humans and for checking: `/` (a text summary), `/stream.m3u`,
  `/now-playing` (JSON). Nothing on this port changes any state.
- Nothing here is Music Assistant specific. MA is only the reason the port is published at all
  (it is not a browser and cannot carry an ingress session); the URL works in VLC, a phone, HA's
  own `media_player` or anything else that takes a radio URL. The page therefore offers it as
  one option, not as *the* way in, and has a **Copy URL** button because typing the host and port
  by hand is exactly where people get it wrong.

## Web interface

`web_server()` is the third task beside `audio_reader()` and `rip_worker()` inside `run()`,
bound to `0.0.0.0:8099` — that number must equal `ingress_port` in `config.yaml`, because
ingress proxies to it inside the container and the port is never published. `ingress: true`
is what puts **Open Web UI** on the add-on page and in the sidebar; `webui:` was deliberately
*not* used, since without a `ports:` mapping that button points at a port nothing listens on.

There is no second state store. `run()` keeps one `status` dict and mutates it while it
listens — level, the last `WEB_LEVELS` (120) chunk levels, `playing`, refusals, threshold and
measured floor, last lookup time and answer, the published track, the rip snapshot and a
40-line event log through `note()` — and `rip_worker()` writes the very object `report()`
publishes to `.../rip` into `status["rip"]`, so the page agrees with Home Assistant by
construction. The page polls `/api/status` once a second. `POST /api/rip` with
`{"action":"start"|"stop"|"gain"}` puts `ON`/`OFF`/`GAIN` on **the same `commands` queue the
MQTT switch uses**, so there is one worker and one code path. The **Casting** panel's
`sending` dropdown picks `video`, `video + audio` or `audio only`, saves it as the
`cast_mode` setting (`PATCH /api/settings`, so it survives a reload and a restart) and sends
it as `mode` on the cast itself. The two audio options are disabled when `stream_enabled` is
off, the dropdown starts from `cast.mode_now` (what the pipeline is actually doing) and then
keeps whatever the user picked, and an `audio` cast sets `cast.mode` so the published state
matches. `PATCH /api/settings` changes
the rip settings (validated in `check_settings()`, applied by `apply_settings()` — see
*Where the web settings live*), and both `/api/status` and the answer carry the settings so the
form can be filled from the same poll. Recordings are served by *name* only
(`GET /files/<name>`, `?download=1`, `DELETE`), resolved inside `rip_dir` with a parent
check: there is no path parameter to traverse, and this is the add-on's only write/delete
surface.

The Casting panel's `players now` row (0.11.61) comes from `VideoCast.refresh_targets()`, which
asks Home Assistant's `/core/api/states` for `media_player.*` whose `media_content_id` points at
`:<CAST_PORT>/` or `:<STREAM_PORT>/`, cached for `CAST_TARGETS_SECONDS` (5 s) because the page
polls every second. That is deliberately not `last_cast`: a cast is often made by the Node-RED
flow, which the add-on never sees, and HA is the only place that knows who is actually playing.
The state matters as well as the URL — HA keeps `media_content_id` after a stop, so `idle`, `off`
and `standby` are excluded or the row would name a television that is doing nothing. `last_cast`
still drives the *asked, not playing* fallback, and an **audio** cast sets it too (0.11.62), or
Stop would have no target to send `media_stop` to.

Everything the page asks for is **relative** (`fetch("api/status")`, `href="files/…"`), which
is what makes it work under the ingress prefix `/api/hassio_ingress/<token>/` without knowing
the prefix. Absolute `/api/...` URLs would hit Home Assistant itself and 404. Artwork is the
exception and stays as published: `/local/vinyl-art/...` is root-relative on the same origin,
which is correct because the ingress page is served from Home Assistant's origin.

The one thing the page hands over to be pasted somewhere else is the **stream URL**, which is
built from `location.hostname` + `STREAM_PORT` because the page cannot know the add-on's port
from inside the container. Its **Copy URL** button goes through `copyText()`, which uses
`navigator.clipboard` only when `window.isSecureContext` is true and otherwise selects a
temporary textarea and calls `document.execCommand("copy")` — ingress on a plain-http HA is not
a secure context, so the clipboard API is simply absent there. The text lives in
`streamUrlText` because `renderStream()` runs on every poll and the click needs the value that
was rendered; the button is disabled while `stream_enabled` is off.

## Testing without a turntable

The add-on image already has every dependency, so use it as the test bed:

```bash
sudo docker exec -i app_local_vinyl_ear sh -c 'cat > /tmp/main_under_test.py' < vinyl_ear/app/main.py
sudo docker exec -i app_local_vinyl_ear sh -c 'cat > /tmp/test.py' < /tmp/local_test.py
sudo docker exec app_local_vinyl_ear python /tmp/test.py
```

When importing a module by path, register it in `sys.modules` **before**
`spec.loader.exec_module()`, otherwise `@dataclasses.dataclass` fails resolving
annotations.

The rip is easy to test the same way and worth testing, because it touches the filesystem:
point `rip_dir` at `/tmp/…`, call `RipRecorder.start()`/`write()`/`finish()` with synthetic
stereo chunks, and check the result with `ffprobe -show_entries
stream=codec_name,channels,sample_rate:format=duration` — a 4 s stereo sine comes out as
`pcm_s16le 44100 2ch 4.000000` for WAV and `flac 44100 2ch 4.000000` for FLAC. To exercise
the MQTT end of it, drive `rip_worker()` with a tape queue and a command queue directly, or
go through `run()` with a fake client that records `on_message` and call
`client.on_message(None, None, Message("ON"))` — that covers thread-safe hand-off, the
worker, the encode and the published state.

For the state machine, monkeypatch `audio_reader` (push synthetic chunks paced at
`CHUNK_SECONDS`), `recognise`, `cache_artwork` and `publish_discovery`, then run
`module.run(cfg, FakeClient())` under `asyncio.wait_for` and print what was published.
Generate tones with `struct.pack("<h", …)`: amplitude 820 is about -35 dBFS, 3600 about
-22 dBFS. That is how the threshold calibration, the silence clearing and the back-off
were verified.

The capture has two halves worth testing without PulseAudio. For the reader, monkeypatch
`mod.parec_command` to return a dummy command and `mod.subprocess` to a shim whose `Popen`
returns a fake process (`stdout.read` that blocks, then one that returns bytes), shrink
`CAPTURE_STALL_SECONDS` and `CAPTURE_RESTART_SECONDS`, and check `audio_reader()` spawns twice,
kills the first process and delivers the second one's chunk. For the loop's side of it, feed
`run()` a fake `audio_reader` that can stop delivering and shrink `CAPTURE_WARN_SECONDS`: the
event list must gain "No audio from the source for Ns — capture stalled?" and then "Audio is
back after Ns".

To exercise the time-based rules in seconds rather than hours, replace `module.time` with
a shim whose `monotonic()` returns a mutable value and whose other attributes fall through
to the real `time` module (`__getattr__`), have the fake `audio_reader` add
`CHUNK_SECONDS` to it per chunk, and jump it forward before the first chunk to fake an
add-on that has been up for hours. Without that jump `last_identified_at`, which is set
at boot, makes "five minutes since the last recognition" false, and the interesting case
(a record starting on an idle add-on) never happens. `mod.chunk_level()` already returns
dBFS, do not feed it to `rms_to_dbfs()`.

For MQTT, read retained payloads from inside the `homeassistant` container (it ships
`paho`) using the credentials in `/config/.storage/core.config_entries`. There is no
long-lived token, so Home Assistant's own state and API cannot be queried directly; use
the storage files under `/config/.storage` instead.

The web UI is worth testing too, because it is the add-on's only write surface, and
`aiohttp` is already in the image. Load `main.py` by path, start
`asyncio.create_task(web_server(cfg, status, commands))` with a hand-made `status` dict and a
`rip_dir` full of fake files, and drive it with a `ClientSession`: `GET /` (200, and the page
has `id="ripButton"`), `GET /api/status` (the rip list skips non-`.flac`/`.wav` names and
directories), `POST /api/rip` with `{"action":"start"}` (leaves `"ON"` on the queue, so the
MQTT switch and the button provably share one path) and with `{"action":"rewind"}` (400,
queue untouched), `GET /files/<name>` (inline) and `?download=1` (attachment),
`GET /files/notes.txt` and `GET /files/%2e%2e%2fmain.py` (both 404), then `DELETE` and check
the file is gone and the listing shrank. Move `WEB_PORT` off 8099 in the harness so it cannot
collide with a real Home Assistant on the developer's machine. The page is one Python string, so
a broken script only shows up in a browser: pull the `<script>` out of the served page and run
`node --check` on it, and check the stream panel offers `id="streamCopy"` with `copyText()` behind
it (its fallback path is what runs under plain-http ingress). Driving `rip_worker()` with a
fake tape and a fake client checks the other half: `status["rip"]` goes `recording` → `idle`,
names the `.wav` while recording and the `.flac` after, and — gotcha 11 — the tape must be
allowed to go *dry* before `OFF` is queued. The whole `run()` can be driven the same way with
`audio_reader`, `recognise`, `cache_artwork`, `publish_discovery`, `find_source` and
`source_channels` monkeypatched and `Shazam` stubbed with a bare class; that is what proves the
page reads the live `status` rather than a snapshot.

The 0.8.0 features are testable the same way, and each has one thing that is easy to get
wrong:

- **Auto-gain** — monkeypatch `mod.source_volume` (return a percent) and
  `mod.set_source_volume` (record the call, return True) instead of shelling out to `pactl`;
  `calibrate_gain()` looks both up in module globals. Feed chunks at a known amplitude
  (`amplitude 4000` ≈ -18 dBFS) and expect the volume the maths implies (≈ 80 % from 50 %
  for a -6 dBFS target), then feed `GAIN` on the command queue and check `status["gain"]`.
- **Auto-rip** — run the whole `run()` with a fake `audio_reader` whose chunks come from a
  mutable `phase` (`music`/`quiet`), shrink `mod.AUTO_START_SECONDS` and
  `mod.AUTO_COMMAND_GUARD_SECONDS` to about a second, set `rip_auto_stop_seconds` to 4 and turn
  `rip_auto_start` **on** to exercise the hands-off path: music → recorded, web `stop` →
  `auto_hold`, music → *still* idle, quiet → "re-armed", music → a second side. Sending the hand
  stop through `POST /api/rip` also proves it shares the MQTT path. With `rip_auto_start`
  **off** (the shipped default) the hand path has to hold too: an `ON` while nothing is playing
  and then 20 s of quiet must *not* stop it (no music heard yet), and a stop must follow 4 s
  after the music ends. That is the case the flag exists for.
- **Trimming** — `loud_window()` takes plain levels, so it needs no audio; `trim_rip()` needs
  ffmpeg, so write a 30 s WAV of 8 s silence, 14 s tone, 8 s silence, trim it and probe: about
  15 s, still `pcm_s16le`, and only the one file left. Do the same with a FLAC (`-c:a flac`
  `side.flac`) and probe it too — a `-c copy` cut of a FLAC *fails* that probe with the original
  length, which is the trap that made the trim look broken while the audio was already right.
  Check the no-op cases as well — levels that never rise all return `None` (nothing is trimmed
  to nothing), as does a side with nothing to cut — and that `find_track_gaps()` cuts still land
  in the right place once `stop_rip()` has added the trim offset back.
- **Splitting** — `find_track_gaps()` takes plain level lists, so it can be checked without
  audio at all; `split_rip()` needs real ffmpeg, so write a 36 s WAV, cut at 12/24 and probe
  the pieces with `ffprobe`. Remember gotcha 14: wait for the `Split …` event, not for idle.

The stream is testable end to end without a turntable, because ffmpeg is on the box: build a
`StreamEncoder`, start `stream_server(cfg, encoder, status)` (move `STREAM_PORT` first), push
synthetic chunks at it from a task, and read `/stream.mp3` with a `ClientSession`. The response
must carry `icy-metaint`; every `metaint` bytes of body must be followed by a length byte and
that many 16-byte groups. Strip those groups and `ffprobe` what is left — it must say `mp3
44100 2ch` — and changing `status["track"]` must change the next block's `StreamTitle`. Two
traps: a listener that closes is only noticed on the next write, so poll `encoder.clients`
instead of asserting immediately after the response context exits; and `push()` drops silently
while ffmpeg is not running, so feed *after* the first connection rather than before it. Run
the same scenario twice with `stream_format` at `mp3` and `flac`: the FLAC pass must have no
`icy-metaint` header at all, and `ffprobe` on the captured bytes must say `codec_name=flac`.
`codec_args()` and the `format`/`content_type` properties can be checked without any audio.

## Release checklist

1. Bump `VERSION` in `vinyl_ear/app/main.py` and `version:` in `vinyl_ear/config.yaml`.
2. `python3 -m py_compile vinyl_ear/app/main.py` — there are no automated tests.
3. `tar -czf - -C vinyl_ear . | ssh <ssh-user>@<ha-host> 'sudo -n tar -xzf - -C /addons/vinyl_ear'`
   so the local install matches the repo (both values are in `AGENTS.local.md`). The
   `-C vinyl_ear` matters: the add-on manifest has to land at `/addons/vinyl_ear/config.yaml`,
   not at `/addons/vinyl_ear/vinyl_ear/config.yaml`. Omitting it is how the add-on directory
   drifted to **0.5.0** while the running container was 0.6.4 — an unnoticed Rebuild would
   have shipped a three-release-old listener. Check `sudo grep '^version' /addons/vinyl_ear/config.yaml`
   and `sudo md5sum /addons/vinyl_ear/app/main.py` against the repo before claiming a release,
   and `sudo ls /addons/vinyl_ear` for a stale nested `vinyl_ear/` left by the old command.
   That nested copy is not merely clutter: it is a **second add-on with the same slug**, the
   supervisor picks it up, and every Rebuild then builds *it* — the symptom is
   `Starting build for local/amd64-addon-vinyl_ear:0.6.4` in `docker logs hassio_supervisor`
   while `/addons/vinyl_ear/config.yaml` says 0.7.0, no new image tag, and the Add-on page
   showing "no update". Nothing in the UI fixes that; delete the nested folder (keep
   `config.yaml Dockerfile requirements.txt run.sh app/` and nothing else), then nudge the
   supervisor, because it caches add-on metadata across restarts: `POST /addons/reload` and
   then `POST /addons/<slug>/update` through `http://supervisor` with the **Home Assistant
   container's** `SUPERVISOR_TOKEN` (`docker exec homeassistant python -` with a script on
   stdin). `curl`ing it from the SSH add-on will not work — its token only reaches core.
4. Commit and push to https://github.com/matthamiltonnz/vinyl-ear (public — check the
   diff for anything installation specific first, see below).
5. The user presses **Rebuild** on the add-on page; Lovelace changes land through an HA
   restart (see above). The build can also be started with `POST /addons/<slug>/rebuild` from
   the Home Assistant container (same script as the reload), which is how 0.9.0 went in: the
   copy, the reload, the update and the rebuild all ran over SSH, and the whole thing took
   about 40 s because the base layers were cached. Afterwards check that
   `docker images | grep vinyl` shows the new tag, that `docker logs app_local_vinyl_ear` says
   `Vinyl Ear <version> starting`, and — a local add-on whose files were copied but never
   reloaded still reports the *old* version, with no update offered, because the supervisor is
   comparing its cached copy of `config.yaml`. `/addons/<slug>/info` is the cheap way to see
   what it believes (`version`, `state`, `update_available`).
6. Remove scratch files from `/config` and `/tmp` — `/config` is their live Home
   Assistant configuration directory.
7. Before pushing: `grep -rInE '([0-9]{1,3}\.){3}[0-9]{1,3}|@|alsa_input|ssh ' --exclude-dir=.git .`
   should return only `<...>` placeholders. The repo is public, so host addresses, emails,
   SSH users, mic source names and broker details must all stay in `AGENTS.local.md`.
8. Commit identity must stay `matthamiltonnz <matthamiltonnz@users.noreply.github.com>`
   (set repo-locally). A personal address crept into the first twelve commits and had to be
   rewritten out; do not let one back in.

## Known limitations

- The web UI only exists through ingress. It has no authentication of its own, so there is
  no `ports:` mapping and no `webui:` — a published 8099 would let anyone on the LAN start,
  stop and delete rips. If it ever has to be exposed, put it behind HA's auth proxy rather
  than adding a password to the page.
- The stream is the one deliberate exception: port 8098 is published because Music Assistant
  is not a browser and cannot carry an ingress session. It serves audio and the current title
  and nothing else, but it is unauthenticated live room audio, which is why it is off unless
  `stream_enabled` says otherwise.
- Shazam here is reverse engineered (`shazamio`): no key, no quota, but it can break.
  ACRCloud or AudD would slot in behind the same interface.
- Obscure and private pressings are simply unknown to Shazam. Rather than holding the last
  title, the listener keeps the album and blanks the track name (`unidentified_track()`,
  `unknown_track: true`) because no `silence_clear_seconds` gap has passed — so a side
  change with less than that much quiet keeps the previous album until the state clears.
- Album and year come from Shazam's catalogue, not the physical pressing;
  `keep_first_album` keeps the first answer but cannot know the sleeve in your hand. The
  same recording also comes back under different names and releases (`Tubular Bells, Pt. 1`
  vs `Tubular Bells (Two Sides Excerpt)`, seen alternating on one side), so a *change* of
  track is only published after `TRACK_CONFIRM_VOTES` sightings inside
  `TRACK_CONFIRM_SECONDS` (`agreed_track()`), and pinning the first title would pin
  whichever variant Shazam happened to answer first — do not add a `keep_first_title`.
- The square camera tile relies on `aspect-ratio` plus `object-fit: cover`; if a client
  letterboxes instead, that is where to look.
- Artwork beside a second live camera would mean two WebRTC sessions of the same stream,
  so the remote card keeps one camera and shows the cached cover next to it.

