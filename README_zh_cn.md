<div align="center">

# SoftCodec — Android 软编码音视频推流库（OpenH264 / x264 + FDK-AAC + RTMP）

**基于 Android NDK / JNI 实现的纯软件音视频直播推流方案：集成 [OpenH264](https://github.com/cisco/openh264) 与 [x264](https://www.videolan.org/developers/x264.html) H.264 视频软编、[FDK-AAC](https://github.com/mstorsjo/fdk-aac) 音频编码、YUV420 格式转换、FLV 封装以及 `librtmp` 实时 RTMP 推流。**

[![Build](https://github.com/BruceWind/SoftCodec/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/BruceWind/SoftCodec/actions/workflows/build.yml)
[![Platform](https://img.shields.io/badge/Platform-Android%20NDK%20%2F%20JNI-3DDC84?logo=android&logoColor=white)](https://developer.android.com/ndk)
[![Video Codec](https://img.shields.io/badge/Video-OpenH264%20%7C%20x264%20(H.264)-blue)](#模块架构说明)
[![Audio Codec](https://img.shields.io/badge/Audio-FDK--AAC-orange)](#核心功能与路线图)
[![Protocol](https://img.shields.io/badge/Protocol-RTMP%20%2F%20FLV-purple)](#音视频推流链路架构)
[![License](https://img.shields.io/badge/License-GPL--3.0-red)](./LINCENSE_CN)
[![GitHub Stars](https://img.shields.io/github/stars/BruceWind/SoftCodec?style=social)](https://github.com/BruceWind/SoftCodec/stargazers)

[English](./README.md) | **简体中文**

</div>

---

## 目录

- [核心功能与路线图](#核心功能与路线图)
- [音视频推流链路架构](#音视频推流链路架构)
- [模块架构说明](#模块架构说明)
- [快速开始：编译与测试推流](#快速开始编译与测试推流)
- [切换编码器与升级原生编解码库](#切换编码器与升级原生编解码库)
- [分支说明与常见问题（FAQ）](#分支说明与常见问题faq)
- [开源协议](#开源协议)

---

## 核心功能与路线图

**SoftCodec** 提供了一套不依赖机型硬件 `MediaCodec` 的 **Android 软件音视频编码与 RTMP 直播推流**完整实现，底层采用 C/C++（NDK / JNI）开发，非常适合学习 Android 音视频推流原理或规避 Android 碎片化硬件编码兼容问题：

- [x] **x264 视频软编码集成**（`:x264-codec` 模块，静态链接 `libx264.a`）
- [x] **Cisco OpenH264 视频软编码集成**（`:openh264-codec` 模块，静态链接 `libopenh264.a`，当前默认启用）
- [x] **FDK-AAC 音频软编码集成**（44.1 kHz、双声道立体声、16-bit PCM 经 `libfdk-aac.a` 编码为 64 kbps AAC）
- [x] **YUV 图像格式转换**（`YUVHelper` 支持 `NV21` <-> `I420`、`YV12` -> `I420`，满足 YUV420p 编码输入要求）
- [x] **FLV 封装与 RTMP 实时推流**（内置 `librtmp` / RTMPDump v2.4，将 H.264 NALUs 与 AAC 音频帧打包推送至 RTMP 服务器）
- [ ] **计划中：** 软件回声消除（AEC，计划引入 `libspeex`）
- [ ] **计划中：** 实时视频滤镜（美颜、亮度增强或 HDR）

---

## 音视频推流链路架构

```text
            Android 手机端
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
|  |  Wi-Fi |<--|   RTMP 推流   |<-----| FLV 封装 &        |
|  +--------+   +---------------+  |   | librtmp (v2.4)    |
|      |                           |   +-------------------+
+------|---------------------------+
       |
       |                RTMP 流媒体服务器（如 Nginx-RTMP / SRS）
       |                  +---------------+
       |                  |    _______    |
       +----------------->|   |_______|   |---> 拉流播放器（VLC / ffplay）
                          |     _____     |
                          |    |_____|    |
                          +---------------+
```

---

## 模块架构说明

| 模块 | 视频编码器 | 音频编码器 | 推流协议 | Native 构建方式 | NDK 版本 | 已配置 ABI |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| [`:openh264-codec`](./openh264-codec)（*默认*） | Cisco **OpenH264**（`libopenh264.a`） | **FDK-AAC**（`libfdk-aac.a`） | `librtmp`（FLV / RTMP） | **CMake**（`3.10.2`） | `21.1.6352462` | `arm64-v8a`, `x86` |
| [`:x264-codec`](./x264-codec) | **x264**（`libx264.a`） | **FDK-AAC**（`libfdk-aac.a`） | `librtmp`（FLV / RTMP） | **ndk-build**（`Android.mk`） | `16.1.4479499` | `arm64-v8a` |
| [`:app`](./app) | 示例 App（`MainActivity`） | `AudioRecorder` | `RtmpHelper` | Gradle | `21.4.7075529` | `arm64-v8a`, `x86` |

> **关于 YUV 格式的说明：** OpenH264 仅支持 **YUV420（I420）** 格式输入（详见 [OpenH264 官方文档](https://github.com/cisco/openh264/wiki#encoder-features)）。示例工程从摄像头采集 `NV21` 预览数据，并通过 [`YUVHelper.nv21ToI420()`](./openh264-codec/src/main/java/io/github/brucewind/softcodec/YUVHelper.java) 转换为 `I420` 后送入编码器。

---

## 快速开始：编译与测试推流

### 1. 编译工程

项目已在 Gradle 中自动指定所需 `ndkVersion`（默认 `:openh264-codec` 使用 **NDK 21**，`:x264-codec` 使用 **NDK 16**），您无需手动下载配置 NDK。执行编译命令时，如本机缺少对应版本的 NDK，Gradle 会自动下载（请保持网络通畅）：

```bash
git clone git@github.com:BruceWind/SoftCodec.git
cd SoftCodec
./gradlew assembleDebug
```

### 2. 搭建 RTMP 流媒体服务器

测试推流前，您需要一台 RTMP 服务器用于接收和转发音视频流。可以参考作者撰写的 Docker 一键搭建教程：

- [使用 Docker 搭建 RTMP 流媒体服务器教程](https://github.com/BruceWind/BruceWind.github.io/blob/master/md/establish-RTMP-server-with-docker.md)

### 3. 配置 RTMP 推流地址并运行

您可以在 App 界面输入框中直接修改推流地址，也可以修改 [`app/src/main/java/com/androidyuan/ui/MainActivity.java`](./app/src/main/java/com/androidyuan/ui/MainActivity.java) 中的默认配置：

```java
private String mRtmpPushUrl = "rtmp://192.168.50.14/live/live";
```

安装到 Android 设备（确保已授予相机与麦克风权限）后，先点击 **Connect** 连接 RTMP 服务器，连接成功后点击 **Start** 即可开始推流。拉流端可使用 **VLC** 或 `ffplay rtmp://<服务器IP>/live/live` 实时观看。

---

## 切换编码器与升级原生编解码库

### 在 OpenH264 与 x264 之间切换

`:openh264-codec` 与 `:x264-codec` 提供了统一的 Java 调用入口（`io.github.brucewind.softcodec.RtmpHelper`）：

1. 在 [`settings.gradle`](./settings.gradle) 中取消注释 `:x264-codec`（或保持默认的 `:openh264-codec`）。
2. 在 [`app/build.gradle`](./app/build.gradle) 中将依赖 `implementation project(':openh264-codec')` 替换为 `implementation project(':x264-codec')`，并按需调整 `ndkVersion` 与 `abiFilters`。

### 自行编译或升级底层编解码静态库

如果您需要升级 `libopenh264`、`libx264`、`libfdk-aac` 版本，或为更多 Android ABI（如 `armeabi-v7a`、`x86_64`）交叉编译静态库，请参考配套编译脚本仓库：

- [BruceWind/CodecLibsBuildSH](https://github.com/BruceWind/CodecLibsBuildSH)

---

## 分支说明与常见问题（FAQ）

### 应该检出哪个分支？
- `master` 分支为**稳定版本**代码，感谢您的 Star。
- 如需查看正在开发中的新特性（如 `dev/camerax`），请切换至对应开发分支。

### 为什么选择软件编码（OpenH264 / x264）而不是系统硬编 `MediaCodec`？
Android 各厂商芯片平台的硬件 `MediaCodec` 存在颜色格式差异和兼容性碎片化问题。采用 **OpenH264** / **x264** 软件编码可以在不同机型上保持一致的 H.264 编码质量与码率控制，同时也非常便于完整理解从 YUV/PCM 采集、音视频编码到 FLV/RTMP 推流的端到端原生链路。

---

## 开源协议

本仓库基于 **GNU General Public License v3.0（GPL-3.0）** 开源协议发布，劳烦您遵守此协议。详见 [LINCENSE_CN](./LINCENSE_CN)（[English LICENSE](./LICENSE)）。
