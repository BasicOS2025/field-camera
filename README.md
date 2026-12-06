# Field Camera

Field Camera is an Android fork of [Open Camera](https://opencamera.sourceforge.io/) with a viewfinder mode strip inspired by the shooting controls in [BSG MGC 9.7.047 V40](https://www.celsoazevedo.com/files/android/google-camera/dev-bsg/f/dl418/6/).

## Capture shortcuts

In portrait orientation, use the lower camera switch to move between photo and video. The strip below the shutter lists the photo modes available for the selected camera. The full photo-mode list remains in quick settings.

| Shortcut | Capture behavior |
| --- | --- |
| Photo | Returns to the standard Open Camera photo mode. |
| HDR | Uses Open Camera's multi-exposure HDR processing. |
| Night | Uses the Camera2 Night extension when available, with Open Camera's low-light noise reduction as a fallback. |
| Portrait | Uses the Camera2 Bokeh extension on supported cameras. |

Enable Camera2 in camera settings to make supported Camera2 features available. Support varies by device and lens. The original photo-mode menu still exposes individual Open Camera modes. The shortcuts use Open Camera processing and Android camera extensions. BSG's HDR+, HDRNet, and V40 processing controls are outside this release.

## Build

Use JDK 17 and Android SDK Platform 36. Open the project in Android Studio or run:

```sh
./gradlew :app:assembleDebug
```

On Windows, use `gradlew.bat :app:assembleDebug`. The debug APK is built at `app/build/outputs/apk/debug/app-debug.apk`. Field Camera has its own Android application ID and can be installed alongside Open Camera.

## Upstream and license

Open Camera is written by Mark Harman and contributors. This fork preserves the [official SourceForge Git history](https://sourceforge.net/p/opencamera/code/) and keeps the [GPL-3.0-or-later license](gpl-3.0.txt) and upstream notices. Third-party notices are included in the source tree.
