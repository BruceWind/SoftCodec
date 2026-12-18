<div align="center">

# SoftCodec — Android Software H.264 / AAC Encoder & RTMP Live Streaming Library

**An Android NDK / JNI live streaming library featuring software H.264 video encoding ([OpenH264](https://github.com/cisco/openh264) & [x264](https://www.videolan.org/developers/x264.html)), [FDK-AAC](https://github.com/mstorsjo/fdk-aac) audio encoding, YUV420 conversion, FLV muxing, and real-time RTMP push via `librtmp`.**

[![Build](https://github.com/BruceWind/SoftCodec/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/BruceWind/SoftCodec/actions/workflows/build.yml)
[![Platform](https://img.shields.io/badge/Platform-Android%20NDK%20%2F%20JNI-3DDC84?logo=android&logoColor=white)](https://developer.android.com/ndk)
[![Video Codec](https://img.shields.io/badge/Video-OpenH264%20%7C%20x264%20(H.264)-blue)](#module-overview)
[![Audio Codec](https://img.shields.io/badge/Audio-FDK--AAC-orange)](#features-and-roadmap)
[![Protocol](https://img.shields.io/badge/Protocol-RTMP%20%2F%20FLV-purple)](#streaming-pipeline-architecture)
[![License](https://img.shields.io/badge/License-GPL--3.0-red)](./LICENSE)
[![GitHub Stars](https://img.shields.io/github/stars/BruceWind/SoftCodec?style=social)](https://github.com/BruceWind/SoftCodec/stargazers)

**English** | [简体中文](./README_zh_cn.md)

</div>

---

## Table of Contents

- [Features and Roadmap](#features-and-roadmap)
- [Streaming Pipeline Architecture](#streaming-pipeline-architecture)
- [Module Overview](#module-overview)
- [Quick Start: Build and Run](#quick-start-build-and-run)
- [Switching Codecs and Upgrading Native Libraries](#switching-codecs-and-upgrading-native-libraries)
- [Branches and FAQ](#branches-and-faq)
- [License](#license)

---

## Features and Roadmap

**SoftCodec** provides a complete, hardware-independent **Android software encoding & RTMP publishing** pipeline written in C/C++ (NDK/JNI) and Java — ideal for learning Android audio/video live streaming or avoiding fragmented Android `MediaCodec` hardware compatibility issues.

- [x] **Software H.264 Video Encoding with x264** (`:x264-codec` module via `libx264.a`)
- [x] **Software H.264 Video Encoding with Cisco OpenH264** (`:openh264-codec` module via `libopenh264.a`, active by default)
- [x] **Software AAC Audio Encoding with FDK-AAC** (44.1 kHz, Stereo, 16-bit PCM encoded to 64 kbps AAC via `libfdk-aac.a`)
- [x] **YUV Color Space Conversion** (`YUVHelper` supporting `NV21` <-> `I420` and `YV12` -> `I420` for YUV420p encoders)
- [x] **FLV Muxing & RTMP Live Streaming** (pushes H.264 NALUs + AAC frames to any RTMP server via `librtmp` / RTMPDump v2.4)
- [ ] **Roadmap:** Software Acoustic Echo Cancellation (AEC), e.g., integrating `libspeex`
- [ ] **Roadmap:** Real-time video filters (beauty, brightness enhancement, or HDR)

---

## Streaming Pipeline Architecture

```text
           Android Device
+----------------------------------+
|                                  |
|  +--------+   +---------------+  |   +-------------------+
|  | Camera |-->| YUV (NV21)    |----->| YUV420p (I420)    |
|  +--------+   +---------------+  |   +-------------------+
|                                  |             |
|                                  |             v
|  +--------+   +---------------+  |   +-------------------+
|  |  Mic   |-->| PCM (44.1kHz) |--+-->| SoftCodec (JNI)   |
|  +--------+   +---------------+  |   | OpenH264 / x264   |
|                                  |   | + FDK-AAC         |
|                                  |   +-------------------+
|                                  |             |
|                                  |             v
|                                  |   +-------------------+
|                                  |   | H.264 NALs + AAC  |
|                                  |   +-------------------+
|                                  |             |
|                                  |             v
|  +--------+   +---------------+  |   +-------------------+
|  |  Wi-Fi |<--|  RTMP Stream  |<-----| FLV Muxer &       |
|  +--------+   +---------------+  |   | librtmp (v2.4)    |
|      |                           |   +-------------------+
+------|---------------------------+
       |
       |                RTMP Server (e.g. Nginx-RTMP / SRS)
       |                  +---------------+
       |                  |    _______    |
       +----------------->|   |_______|   |---> Video Players (VLC / ffplay)
                          |     _____     |
                          |    |_____|    |
                          +---------------+
```

---

## Module Overview

| Module | Video Encoder | Audio Encoder | Streaming | Native Build | NDK Version | Configured ABIs |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| [`:openh264-codec`](./openh264-codec) *(default)* | Cisco **OpenH264** (`libopenh264.a`) | **FDK-AAC** (`libfdk-aac.a`) | `librtmp` (FLV/RTMP) | **CMake** (`3.10.2`) | `21.1.6352462` | `arm64-v8a`, `x86` |
| [`:x264-codec`](./x264-codec) | **x264** (`libx264.a`) | **FDK-AAC** (`libfdk-aac.a`) | `librtmp` (FLV/RTMP) | **ndk-build** (`Android.mk`) | `16.1.4479499` | `arm64-v8a` |
| [`:app`](./app) | Demo app (`MainActivity`) | `AudioRecorder` | `RtmpHelper` | Gradle | `21.4.7075529` | `arm64-v8a`, `x86` |

> **Note on YUV Format:** OpenH264 only accepts **YUV420 (`I420`)** input (see [OpenH264 Encoder Features](https://github.com/cisco/openh264/wiki#encoder-features)). The demo app captures camera preview frames in `NV21` and converts them via [`YUVHelper.nv21ToI420()`](./openh264-codec/src/main/java/io/github/brucewind/softcodec/YUVHelper.java) before encoding.

---

## Quick Start: Build and Run

### 1. Build the Project

Each module declares its required `ndkVersion` in Gradle (`NDK 21` for the default `:openh264-codec` module; `NDK 16` for `:x264-codec`). You do **not** need to download the NDK manually — Gradle will automatically download the matching NDK version when you run:

```bash
git clone git@github.com:BruceWind/SoftCodec.git
cd SoftCodec
./gradlew assembleDebug
```

### 2. Set Up an RTMP Server

To receive and play the live stream pushed by the app, you need an RTMP server (such as Nginx-RTMP or SRS). Follow this step-by-step Docker guide:

- [How to Establish an RTMP Server with Docker](https://github.com/BruceWind/BruceWind.github.io/blob/master/md/establish-RTMP-server-with-docker.md)

### 3. Configure the RTMP Push URL and Start Streaming

You can enter your RTMP URL directly in the app's input field at runtime, or update the default URL in [`app/src/main/java/com/androidyuan/ui/MainActivity.java`](./app/src/main/java/com/androidyuan/ui/MainActivity.java):

```java
private String mRtmpPushUrl = "rtmp://192.168.50.14/live/live";
```

Install the APK on an Android device (with Camera and Microphone permissions granted), tap **Connect** to establish the RTMP handshake, then tap **Start** to begin live streaming. You can play back the stream using **VLC** or `ffplay rtmp://<your-server-ip>/live/live`.

---

## Switching Codecs and Upgrading Native Libraries

### Switch Between OpenH264 and x264

Both `:openh264-codec` and `:x264-codec` expose the same Java API (`io.github.brucewind.softcodec.RtmpHelper`):

1. In [`settings.gradle`](./settings.gradle), enable `:x264-codec` (or keep `:openh264-codec`).
2. In [`app/build.gradle`](./app/build.gradle), switch `implementation project(':openh264-codec')` to `implementation project(':x264-codec')` and align `ndkVersion` / `abiFilters` if needed.

### Upgrade or Rebuild Native Codec Libraries

If you want to upgrade `libopenh264`, `libx264`, or `libfdk-aac`, or compile additional Android ABIs (such as `armeabi-v7a` or `x86_64`), check out the companion build-scripts repository:

- [BruceWind/CodecLibsBuildSH](https://github.com/BruceWind/CodecLibsBuildSH)

---

## Branches and FAQ

### Which branch should I use?
- The `master` branch contains the latest **stable** code.
- Check out other branches (such as `dev/camerax`) if you want to explore features under active development.

### Why use software encoding (`OpenH264` / `x264`) instead of Android `MediaCodec`?
While hardware `MediaCodec` is power-efficient, behavior and supported color formats vary widely across Android SoCs and OEMs. Software encoders like **OpenH264** and **x264** provide consistent cross-device H.264 output, deterministic rate control, and an accessible native C/C++ reference for Android audio/video pipelines.

---

## License

This project is licensed under the **GNU General Public License v3.0 (GPL-3.0)** — see [LICENSE](./LICENSE) ([中文译本](./LINCENSE_CN)) for details.
