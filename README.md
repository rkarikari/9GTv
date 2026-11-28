# 9GTv

© RNK 9G5AR RadioSport

Android terrestrial digital TV (DVB-T / DVB-T2) player for RTL-SDR dongles
(RTL-SDR Blog **V3**, R820T2 tuner), connected via USB-OTG.

## Features

- **Live DVB-T / DVB-T2 playback** of whatever your antenna picks up,
  decoded by AndroidX Media3 (ExoPlayer) directly from the tuner's raw
  MPEG-TS transfer socket -- no re-encoding. The player's standard OSD
  next/previous buttons switch to the next/previous stored channel
  (wrapping around at the ends) instead of their normal ExoPlayer-playlist
  behavior. Under the hood this closes and reopens the driver session for
  each switch (the bundled driver only supports one transfer-socket client
  per session, so it can't be re-tuned in place the way the IPTV
  restream's channel switching can) -- since the USB device is already
  open/permitted, this is fast and doesn't show a picker dialog. The
  buttons only appear/enable when more than one channel is stored, and
  are disabled while a recording is in progress. A channel that's
  rejected outright (e.g. an unsupported tune) or never achieves signal
  lock within a few seconds (temporarily off air, a stored channel
  that's no longer broadcasting, etc.) is automatically skipped in favor
  of the next one in the same direction, rather than leaving the screen
  stuck or erroring out on a single bad station -- cheaply, on the same
  driver session, when the failure happened before playback ever started,
  falling back to a full session reopen only when it didn't.
- **Station drum.** The stored-station list on the main screen is a rotating
  drum (ported from the 9G Antenna app's "Types" drum) instead of a flat
  list. The stations sit on the surface of a cylinder seen through a window
  that shows three at a time (previous / selected / next). Swipe up/down to
  rotate; a flick keeps it spinning with inertia and a detent spring clicks
  the nearest station into the slot (a touch catches a spinning drum, a tap
  on a side station steps to it, a tap on the centre station -- or the
  **Watch** button -- opens it, exactly like tapping a row used to).
  ▲ Prev / Next ▼, D-pad up/down + Enter and TalkBack actions do the same.
  A light haptic tick marks each station passing the slot, a firmer click
  marks the lock, and a buzz marks an end stop; the same events are mirrored
  on screen (flicking side pawls, a small thud), and a *Haptics* chip turns
  the vibration off (remembered). The drum reopens on the station you last
  settled on. While a scan is running the drum can still be turned to
  browse, but opening a station stays disabled (the scan owns the tuner), and
  stations found mid-scan are appended without disturbing a drum you are
  spinning. Code: `drum/DrumPhysics.kt` (pure Kotlin, unit-tested by
  `DrumPhysicsTest`, run with `./gradlew testDebugUnitTest`),
  `drum/ChannelDrumView.kt` (custom View: drawing + gestures) and
  `drum/ChannelDrumPanel.kt` (drum + controls, same submit / addIfNew /
  snapshot / setClicksEnabled API the old `ChannelAdapter` had).
- **Live signal meter.** The space under the station drum shows the signal of
  whichever station is in the drum's slot, continuously (about five updates a
  second), as a segmented bar: one segment per dB of SNR, 0-30 dB. A white
  marker on the bar is the **minimum SNR needed to view the channel** (DVB-T
  16 dB, DVB-T2 18 dB), segments below it light amber and from it on green, and
  an outlined segment holds the recent **peak** (4 s) so two antenna positions
  can be compared. Above the bar a verdict reads NO SIGNAL / NO LOCK / WEAK
  (locked but under the minimum) / VIEWABLE / STRONG (4 dB of headroom); below
  it the numbers: SNR, the minimum and the driver's RF %. Turn the drum and the
  tuner retunes in place once it rests on a station. A **Stop / Start** button
  on the card turns the meter off and on (remembered).
  How it works with the single-client driver: while the main screen is showing
  and nothing else needs the tuner, `signal/SignalMonitor` holds one driver
  session (control socket for tune + status, transfer socket connected and
  drained so the driver's 60 s accept timeout does not end the session). Scan,
  Watch and Start IPTV server first close it cleanly and wait until the driver's
  old session is really gone; the meter reopens a couple of seconds after the
  scan / stream / player is done, and stops whenever the screen is hidden.
  While it runs the dongle stays powered and the driver's foreground
  notification stays up. If no tuner can be opened the card says so and does
  not retry until you press Start or plug a dongle in.
  Limits to know about: the meter is SNR, not raw antenna power, and the RTL2832
  front end only reports SNR / RF once its demodulator has acquired the
  signal, so it reads NO SIGNAL until the antenna is good enough for that. The
  minimums are for the common broadcast modes (64-QAM 2/3 / 256-QAM 2/3), since
  the driver does not report the station's modulation; they are constants in
  `signal/SignalQuality.kt`. Code: `signal/SignalQuality.kt` (pure Kotlin,
  unit-tested by `SignalQualityTest`), `signal/SignalMonitor.kt`,
  `signal/SignalMeterView.kt` (the bar) and the card in
  `drum/ChannelDrumPanel.kt`.
- **Channel scanning** across a configurable frequency range: tries DVB-T2
  first at each frequency and falls back to DVB-T, storing every channel
  with a locked signal and a discoverable video PID.
- **Recording** the currently-playing channel to a raw `.ts` file (the
  exact bytes handed to ExoPlayer, so recordings play back through the
  same TS path as live channels). Every recording is started with a
  max-duration and max-size safety limit, like a hardware PVR, so an
  unattended recording can't silently fill the disk. Recordings can be
  written to app-private storage or to a user-picked folder (e.g. a USB
  drive or SD card) via Storage Access Framework, with automatic fallback
  to app-private storage if that folder's permission is ever revoked.
  A dedicated **Recordings** screen (reachable from either the main screen
  or the player's diagnostic panel) lists, plays back, and deletes past
  recordings, and lets you change the storage location and limits.
- **On-device diagnostic panel**, shown during scanning and live playback,
  with a fixed set of tiles (control socket, tune request, tuner lock/
  signal, transfer socket, PID filter, TS data flow, raw PSI content,
  ExoPlayer state, tracks/errors, recording) that update live from every
  stage of the tune -> transfer-socket -> extractor -> renderer pipeline.
  Meant to let a black-screen report be diagnosed from one glance instead
  of a logcat capture.
- **IPTV restreaming to other devices on the same network** -- turns the
  tuner into a small IPTV headend so a smart TV, VLC, Kodi/Jellyfin, or
  another IPTV box can watch the same live channel without installing
  9GTv itself. Two independent delivery paths run at the same time from
  the same PID-filtered byte stream, started together from the single
  "Start IPTV server" control:
  - **HTTP + M3U playlist** (`http://<this device's IP>:8080/playlist.m3u`,
    each entry pointing at `/stream.ts?ch=<index>`): works with any player
    that speaks plain HTTP, and lets a multi-entry-playlist-aware player
    like VLC switch which 9GTv channel is live from its own playlist UI or
    next/previous-track controls -- the app re-tunes the dongle in place,
    no need to return to the 9GTv screen. Only one HTTP client can be
    attached to the live stream at a time (the driver's transfer socket
    accepts exactly one connection per session).
  - **UDP multicast** (`udp://@239.9.7.84:5004`, fixed group/port, join
    from VLC's Open Network Stream): any number of LAN devices can join at
    once, since fan-out happens in the network's own multicast
    routing/switching rather than in this app. Multicast performance is
    inherently at the mercy of the Wi-Fi network it runs on -- most access
    points transmit multicast frames at a fixed, low, unacknowledged
    "basic rate" rather than each client's normal negotiated link rate, so
    expect noticeably worse and loss-prone playback over Wi-Fi compared to
    HTTP, especially on a busy or weak-signal network. A wired/Ethernet
    path (or an AP with a configurable multicast rate and IGMP snooping
    enabled) will perform far better than typical Wi-Fi.

## How it actually works (read this first)

RTL-SDR's normal "SDR mode" (`librtlsdr` / `rtl_sdr` / `rtl_tcp`) tops out
around 3 MHz of instantaneous bandwidth on the host side. DVB-T and DVB-T2
need 6-8 MHz. So generic SDR IQ capture **cannot** receive real digital
terrestrial broadcasts -- this is a hardware/USB throughput limit, not a
software one.

What actually works is the RTL2832U chip's **built-in hardware DVB-T/T2
demodulator**, accessed through a dedicated driver. That driver is now
**bundled directly into 9GTv** as three vendored Gradle library modules,
sourced verbatim from AndroidDvbDriver (GPLv2+):

```
RTL-SDR dongle (USB-OTG)
        │  (raw USB, hardware DVB-T/T2 demod happens on-chip)
        ▼
:usbxfer   -- native (JNI) bulk USB transfer glue
:drivers   -- R820T2 tuner + RTL2832U demodulator drivers
:dvbservice -- DeviceChooserActivity + DvbService: opens the tuner and
               exposes 2 local TCP ports, all in-process
  vendored from https://github.com/signalwareltd/AndroidDvbDriver (GPLv2+)
        │  in-process activity call -> returns 2 local TCP ports
        │  (control port: tune/status/PID-filter commands)
        │  (transfer port: raw MPEG-2 transport stream)
        ▼
com.radiosport.ninegtv.app (this app's own code)
  - DvbDriverContract.kt  -- launches the bundled DeviceChooserActivity
  - DvbControlSocket.kt   -- byte-exact client for the control protocol
  - DvbTsDataSource.kt    -- Media3 DataSource reading the TS socket
  - PsiParser.kt          -- minimal PAT/PMT/SDT parser, scan-time only
  - ExoPlayer/Media3 1.11 -- does ALL real demuxing/decoding of the TS
  - IptvServer.kt         -- optionally fans the same TS bytes out over
                             HTTP and UDP multicast to other LAN devices
  - RecordingTap.kt / RecordingSession.kt -- optionally taps the same TS
                             bytes to a file
```

9GTv does not implement any USB, tuner, or DVB-T/T2 demodulation code
itself, and does not implement MPEG-TS demuxing or H.264/HEVC/AAC/AC-3
decoding itself. Those are handled by, respectively, the bundled
AndroidDvbDriver modules and by AndroidX Media3 (ExoPlayer). Only the
*distribution model* changed: the driver used to live in a separately
installed app talking over a `dtvdriver://` intent; it now compiles
straight into this APK and is reached via an in-process activity call
with the exact same TCP wire contract, so no separate driver install step
is needed anymore.

## Requirements

- An Android device with USB Host / OTG support.
- An RTL-SDR V3 dongle + a USB-OTG adapter/cable + a TV antenna.
- That's it -- the driver ships inside the 9GTv APK, so there's no
  separate "DVB-T Driver" app to install alongside it anymore.
- For the optional IPTV restream/multicast features: a Wi-Fi or Ethernet
  network shared with whatever device you want to watch on. No extra
  hardware or accounts -- both paths are served directly by the app.

## Driver license note

The bundled `:usbxfer`, `:drivers`, and `:dvbservice` modules are copied
verbatim (source, unmodified) from
https://github.com/signalwareltd/AndroidDvbDriver and remain licensed
GPLv2+ under their original copyright (Signalware Ltd). Because 9GTv now
links this GPLv2+ code directly into its own binary rather than talking
to it as a separate process, the combined APK is itself subject to
GPLv2+'s terms -- see the License section below and the upstream
project's COPYING file before redistributing.

## Building

The Gradle wrapper (`gradlew` / `gradlew.bat` / `gradle/wrapper/`) is
bundled in this repo and pinned to Gradle 8.12
(`gradle/wrapper/gradle-wrapper.properties`), so no separate Gradle
install is required.

**Option A -- Android Studio (recommended)**
Just open this folder in Android Studio and build/run directly using the
IDE's bundled Gradle.

**Option B -- command line**
```
./gradlew assembleDebug
```

## Distribution note

The upstream driver project's own README explicitly warns that Google
Play has suspended DVB-T-capable apps in the past over copyright-related
policy concerns, and recommends not including TV screenshots and being
explicit that the app bundles no content of its own (all content is
whatever the user's antenna picks up over the air). 9GTv follows the same
guidance and is intended primarily for sideloading / F-Droid-style
distribution rather than Play Store.

## License

GPLv2+. This project now directly bundles GPLv2+-licensed source
(`:usbxfer`, `:drivers`, `:dvbservice`) from AndroidDvbDriver, so the
whole app -- not just the driver portion -- must be distributed under
GPLv2+ terms. See the COPYING conventions of the upstream project
(https://github.com/signalwareltd/AndroidDvbDriver) for details before
redistributing, and keep the copyright headers in the vendored module
sources intact.
