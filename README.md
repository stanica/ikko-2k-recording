# Enable 4K and QHD Video Recording on the iKKO MindOne

Magisk module that enables higher resolution video recording on the iKKO MindOne by adding missing CamcorderProfile entries and raising encoder resolution caps.

## Problem

The iKKO MindOne has a 50MP Sony IMX766 sensor. The camera HAL fully supports 4K (3840x2160) video output, but the vendor never added a 2160p CamcorderProfile to `media_profiles_V1_0.xml`, so the stock camera app only offers up to 1080p.

## What This Module Does

Overlays `/vendor/etc/media_profiles_V1_0.xml` with a modified version that adds:

| Profile | Resolution | Aspect Ratio | Bitrate |
|---------|-----------|-------------|---------|
| **2160p** | 3840x2160 | 16:9 | 42 Mbps |
| **qhd** | 2560x1440 | 16:9 | 30 Mbps |
| **4kdci** | 4096x2304 | 16:9 | 48 Mbps |

Plus corresponding timelapse profiles, and raises VideoEncoderCap limits for H.264 and HEVC from 1920x1080 to 4096x2304.

## Known Issues

The stock SXSCamera app may freeze when selecting 4K because it tries to set preview, recording, and snapshot surfaces all at 3840x2160 simultaneously, which exceeds the MediaTek camera HAL's stream combination limits. Third-party camera apps (Open Camera, etc.) handle this correctly by using a smaller preview surface.

## Install

1. Download `camera_4k_unlock.zip` from [Releases](../../releases)
2. Install via Magisk app or `magisk --install-module camera_4k_unlock.zip`
3. Reboot

## Tested On

- iKKO MindOne firmware v2.112.5.92(1204)
- Android 15 (SDK 35)
- Magisk 30.6
