# Enable QHD (2K) Video Recording on the iKKO MindOne

Magisk module that enables QHD (2560x1440) video recording on the iKKO MindOne by adding the missing QHD CamcorderProfile to `media_profiles_V1_0.xml`.

## Problem

The iKKO MindOne has a 50MP Sony IMX766 sensor capable of high-resolution output, but the vendor only included CamcorderProfiles up to 1080p. The stock SXSCamera app reads available profiles from `media_profiles_V1_0.xml` to populate the video resolution picker, so the maximum selectable resolution is 1080p.

## Hardware Limits

The MediaTek MT6789 hardware video encoders (both H.264 and HEVC) cap at **2560x1440**. 4K (3840x2160) encoding is not possible on this SoC despite the sensor supporting 4K output.

## What This Module Does

Overlays `/vendor/etc/media_profiles_V1_0.xml` with a modified version that enables QHD on both the **rear (`cameraId="0"`)** and **flipped/front (`cameraId="1"`)** cameras:

| Profile | Cameras | Resolution | Aspect Ratio | Bitrate |
|---------|---------|-----------|-------------|---------|
| **QHD** (`qhd` / `timelapseqhd`) | Rear (`0`) & Front (`1`) | 2560x1440 | 16:9 | 30 Mbps |
| **High** (`high`) | Rear (`0`) & Front (`1`) | 2560x1440 | 16:9 | 30 Mbps |

- Raises `VideoEncoderCap` limits for H.264 and HEVC from `1920x1080` to `2560x1440`.
- Updating `quality="high"` (`CamcorderProfile.QUALITY_HIGH`) to `2560x1440` also enables 2K recording in third-party apps (such as RaceChrono) that offer a **High** quality setting instead of an explicit QHD/1440p option.

## Important: Clear Camera Data After Install

After installing and rebooting, you **must** clear the camera app's data to reset the cached video size preference:

```
adb shell pm clear com.android.camera
```

Otherwise the app may try to use a previously-saved resolution that doesn't work.

## Install

1. Download the zip from [Releases](../../releases)
2. Install via Magisk app or `adb push module.zip /data/local/tmp && adb shell su -c 'magisk --install-module /data/local/tmp/module.zip'`
3. Reboot
4. Clear camera data: `adb shell pm clear com.android.camera`
5. Open camera, switch to video mode, select QHD resolution

## Tested On

- iKKO MindOne firmware v2.112.5.92(1204) / Android 15 (SDK 35) / Magisk 28.1
- iKKO MindOne firmware `MSD01_MindOne_iKKO_V14_20260905` / Android 15 (SDK 35) / Magisk 31.1
