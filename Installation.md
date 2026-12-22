# Installation

## What you need

- An Android phone on **Android 13 or later**.
- For speech: an **on-device speech recogniser with English**. On most phones that is Android
  System Intelligence (see [Troubleshooting](Troubleshooting#listen-says-the-phone-has-no-english)).
- For reading aloud: a text-to-speech engine with an English voice, for example Google's.
- A computer with `adb` (Android's platform tools), to install the app over USB.

## Get the app

Take `panorama-0.1.0.apk` and `SHA256SUMS` from the release `panorama-v0.1.0` of panorama's
repository, and check the app against the sums:

```bash
curl -fLO https://github.com/juanpons/panorama/releases/download/panorama-v0.1.0/panorama-0.1.0.apk
curl -fLO https://github.com/juanpons/panorama/releases/download/panorama-v0.1.0/SHA256SUMS
sha256sum -c --ignore-missing SHA256SUMS
```

It answers `panorama-0.1.0.apk: OK`. On Windows, where there is no `sha256sum`, PowerShell's
`Get-FileHash panorama-0.1.0.apk` prints the app's SHA-256: compare it with the app's line in
`SHA256SUMS`.

The release also has `panorama-core-<version>.zip`, the same service with no phone, which
`bin/panorama serve` starts.

**Between releases**, CI builds a debug APK on every push and keeps it as the artifact
`app-<commit>`. Open the repository's **Actions** page, choose a green run of `main`, and
download and unzip that artifact. It holds `app-debug.apk`.

## Install it

Turn on **USB debugging** on the phone (Settings > About phone > tap the build number seven times,
then Settings > Developer options > USB debugging). Connect the phone, allow the computer when
the phone asks, then:

```
adb install -r panorama-0.1.0.apk
```

It answers `Success`. (CI's build is named `app-debug.apk`.)

`-r` keeps the app's data when it updates an earlier install. You can also copy the APK to the
phone and open it there, allowing installs from that source.

## First start

Open **panorama**. The main screen shows the title, the **Serving** switch, the address
connections reach, **Mute**, the list of connections, and **Add connection** and **Settings**.

1. **Switch Serving on.** panorama asks to be left out of battery optimisation. Allow it, or
   Android may stop serving while the screen is off.
2. **Allow notifications** when asked. The notification shade then shows that panorama serves,
   and at which address. Posts that arrive while their conversation isn't open are notified too.
3. **The camera and the microphone** are asked for the first time you touch the camera's picture
   or "Listen". The app works without them: only photos or speech stop.

panorama serves connections on **port 8770**, at the address the main screen shows. It is
normally the phone's Wi-Fi address, `http://<phone-address>:8770/mcp`. Serving goes on
with the screen off or another app in front. It resumes by itself after the phone restarts and
is unlocked, which can take about a minute.

## Permissions

| Permission | Why |
|---|---|
| Internet, network state, Wi-Fi lock, wake lock | To serve connections, including while the screen is off |
| Foreground service | Serving runs as a service with its own notification |
| Notifications | The serving notification and notified posts |
| Run at startup | To serve again after a restart |
| Ignore battery optimisation | So Android doesn't stop serving |
| Camera | Photos, only while a conversation's screen is in front |
| Microphone | "Listen", only while a conversation's screen is in front, and "Keep listening", which the notification shade shows while it goes on away from that screen |

You can change any of these later: **Settings > Permissions and notifications** opens Android's
page for panorama.

## Updating

Install the new APK the same way, with `adb install -r`. Connections, conversations and settings
stay. The app is never backed up to the cloud (`allowBackup` is off).

Next: [Connections](Connections), to let your assistant in, then the [Tutorial](Tutorial).
