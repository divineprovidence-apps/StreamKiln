<p align="center">
  <img src="streamkiln-logo.svg" width="96" alt="StreamKiln logo">
</p>

<h1 align="center">StreamKiln</h1>

<p align="center">
  Free, lightweight live streaming and recording for Windows.<br>
  Stream to Twitch, YouTube, Kick and Loco at once, and use your phone as a camera or screen.
</p>

<p align="center">
  <a href="../../releases/latest"><b>Download the latest release</b></a>
</p>

---

## Why StreamKiln

- **Light on your PC.** Encoding runs on your graphics card (NVIDIA, AMD or
  Intel), so your games keep their frame rate.
- **Stream to several platforms at once:** Twitch, YouTube, Kick, Loco, or any
  RTMP server.
- **No ads, no tracking, no account needed.** Your stream keys stay in Windows
  Credential Manager.
- **Your phone is a source.** Use its camera, screen, mic and game audio, over
  Wi-Fi or a USB cable.

## Features

**Scenes and sources**
- Monitors, windows and games
- Webcams
- Images, colours and text
- Video and audio files
- Web pages
- Microphones and desktop sound
- Switch scenes with a smooth fade or a global hotkey

**Streaming and recording**
- Hardware encoding with NVIDIA NVENC, AMD AMF or Intel Quick Sync, with a
  software fallback
- Stream to several platforms at the same time
- Sign in to Twitch, YouTube or Kick and StreamKiln fills in your stream key
- Record to MKV, while streaming or on its own

**Camera and microphone**
- Background removal, blur, replacement and green screen, with no green cloth
  needed (AI runs on your GPU)
- Microphone noise suppression and automatic level

**Chat**
- Twitch, YouTube, Kick and Loco chat, inside the app

**Phone as a source (Android)**
- **USB cable, no app needed:**
  - your phone screen, game audio, camera and mic
  - made for gaming phones: nothing extra runs on the phone to use up RAM
- **StreamKiln Companion app:** camera, screen, mic and game audio over Wi-Fi
  or USB. You pair it once with a QR code.
- **Browser camera:** scan a QR code and your phone's browser sends its camera.
- **SRT:** works with any screen-streaming app that sends SRT.

## Requirements

- Windows 10 or 11, 64-bit
- **GStreamer runtime** (free, see step 1 below)
- Recommended: a graphics card from the last few years (NVIDIA, AMD or Intel)
  for hardware encoding and camera effects
- For phone over USB: Android 11 or later for game audio and mic, and Android
  12 or later for the camera

## Install

1. **Install GStreamer.**
   - Download the **MSVC 64-bit runtime** installer from
     [gstreamer.freedesktop.org/download](https://gstreamer.freedesktop.org/download/).
   - Run it and choose **Complete**.
   - Add `C:\Program Files\gstreamer\1.0\msvc_x86_64\bin` to your `Path`:
     Start → "Edit the system environment variables" → Environment
     Variables → Path → New.
2. **Install StreamKiln.** Download the installer (`.exe` or `.msi`) from the
   [latest release](../../releases/latest) and run it.
3. Start StreamKiln.

> Windows SmartScreen may warn about a new, unsigned app. Click
> **More info → Run anyway**.

## Quick start

1. **Add sources.** Add sources to a scene, such as your game or screen, your
   webcam and your mic.
2. **Set where to stream.**
   - Open **Stream settings** and pick a platform.
   - Either sign in, or paste your stream key.
   - Add more platforms if you want to stream to several at once.
3. **Go live.** Press **Start streaming**, or **Start recording** to save a
   file.

### Using your Android phone over USB

1. On the phone, turn on USB debugging:
   - Go to **Settings → About phone** and tap **Build number** 7 times.
   - Then go to **Settings → System → Developer options** and turn on
     **USB debugging**.
2. Plug the phone into your PC and tap **Allow** on the phone.
3. In StreamKiln, open **Phone → USB cable** and turn it on.
   - The first time, StreamKiln offers to download Google's `adb` tool (about
     7 MB).
4. Add the **Phone screen** or **Phone camera** source to your scene. The
   phone's mic and game audio appear in the mixer.

Banking, payment and some video apps show up black. Android blocks capturing
them.

## Where your data is kept

| What | Where |
| --- | --- |
| Settings | `%APPDATA%\com.divineprovidence.streamkiln` |
| Stream keys and sign-ins | Windows Credential Manager |
| Logs | `%LOCALAPPDATA%\StreamKiln\logs` |
| Recordings | `Videos\StreamKiln`, or a folder you choose |

StreamKiln collects no usage data. It contacts only the services you use: the
platforms you stream to or sign in to, and Google's download server if you
download `adb`.

## Report a problem

Open an [issue](../../issues) and include:

- what you did and what happened
- your Windows version and graphics card
- the log file `%LOCALAPPDATA%\StreamKiln\logs\streamkiln.log`

Check the log before you attach it. It may contain your channel names.

## Support the project

StreamKiln is free and made in spare time. If it helps you, you can support it:

- [Buy Me a Coffee](https://buymeacoffee.com/divineprovidence)
- [Ko-fi](https://ko-fi.com/divineprovidence)
- [Liberapay](https://liberapay.com/divineprovidence/donate)

## Credits

StreamKiln is built on:

- [GStreamer](https://gstreamer.freedesktop.org)
- [Tauri](https://tauri.app)
- [scrcpy](https://github.com/Genymobile/scrcpy) (Apache-2.0), for phone
  capture over USB
- [RNNoise](https://jmvalin.ca/demo/rnnoise/), for noise suppression
- MediaPipe selfie segmentation, for camera effects
