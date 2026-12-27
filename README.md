# Tempra RMM – Android agent (test builds)

Download page for test builds of the Tempra RMM Android agent
(`it.agsmedia.temprarmm.agent`). The source code is not published here.

## Download

Get `app-release.apk` from the latest
[release](https://github.com/stefanozanarini/tempra-rmm-android/releases/latest).

Builds are signed with this certificate (`CN=Stefano Zanarini, O=AGS Media, C=IT`),
SHA-256:

```
99:A8:50:17:F7:D5:32:0A:A1:A0:6A:60:55:26:9F:1F:C8:6E:4B:3A:43:E2:48:DA:01:86:E8:6D:24:F1:27:59
```

## Current build

The current build is a **feasibility prototype**. It does not connect
to any server. It shows on the phone what an agent could read and do
(device details, visible apps, phone number, screen capture,
accessibility gestures), and it can share that report as text.

Play Protect warns about it because it asks for accessibility and
screen-capture access: tap *More details → Install anyway*, or install it
with `adb install app-release.apk`.
