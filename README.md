# PocketMic

Use your iPhone as a microphone and speaker for your Mac or Windows PC, over Wi-Fi or USB. No account, no cloud.

把 iPhone 变成 Mac / Windows 电脑的麦克风和扬声器，支持 Wi-Fi 和 USB。无需账号，不经过云端。

**Download page / 下载页：<https://yonhou.github.io/PocketMic-Releases/>**

| Platform | Get it |
|---|---|
| iPhone (iOS 16+) | App Store (coming soon) |
| Windows 10/11 (64-bit) | `PocketMic-Windows-x64.zip` from [Releases](https://github.com/Yonhou/PocketMic-Releases/releases/latest) |
| macOS 13+ (Apple silicon & Intel) | `PocketMic-macOS.zip` from [Releases](https://github.com/Yonhou/PocketMic-Releases/releases/latest) — notarized by Apple |

## Quick start

1. Install PocketMic on your iPhone and your computer.
2. Open PocketMic on the iPhone and tap the big button. Use the same Wi-Fi as the computer, or plug in a USB cable.
3. On the computer, choose your iPhone and click **Connect**. The first time, confirm the 6-digit code shown on both devices.
4. In your meeting app, select **PocketMic** as the microphone and speaker.

## Windows notes

- Portable build: unzip and run `PocketMicWindows.exe`. Data is stored next to the exe while `PocketMic.portable` is present.
- The app is not code-signed yet, so SmartScreen may warn you: choose **More info → Run anyway**. Verify the download with the SHA-256 listed in the release notes.
- Windows needs a virtual sound card (VB-CABLE) and Apple's Mobile Device Service for USB. PocketMic installs both with one click after downloading them from their official sources.

## Privacy

Audio travels directly between your iPhone and your computer, encrypted with WebRTC (DTLS-SRTP) on the local network or over the USB cable. PocketMic has no accounts, servers, or analytics.

This repository only hosts the download page and release binaries.
