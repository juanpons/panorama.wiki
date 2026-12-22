# Troubleshooting

## "Listen" says the phone has no English

panorama recognises speech only on the phone, so that no sound leaves it. It needs Android's
on-device recogniser with English installed. On most phones that is **Android System
Intelligence**:

Android System Intelligence's settings > **On-device speech recognition** > **Add a language** >
**English (US)**. The download is about 63 MB.

panorama opens that page when "Listen" finds no English. If it can't, look for Android System
Intelligence under Settings > Apps. A phone with no on-device recogniser at all can't listen, and
the screen says so. panorama won't use a recogniser that may send sound to a server.

## The recogniser mishears

The recognition is the phone's, not panorama's. Numbers come as digits ("port two" → "Port 2"),
and short words can be misheard ("port" → "part"). Speak a little more slowly, and wait for the
pause before touching anything. Touching "Listen" again sends at once, so touch it only after
your last word.

## Posts aren't read aloud

- Check that **Mute** is off.
- The post may have been sent with `speak: false`. Only texts are read: an image alone isn't.
- Check that a text-to-speech engine with an English voice is installed: Android's Settings >
  Accessibility > Text-to-speech.

## Connections can't reach the phone

- **Serving** must be on, and the notification shade should say so with the address.
- The connection must use the address the main screen shows now. It changes when the phone joins
  another network.
- The computer and the phone must be on the same network, or a VPN both are on. Some guest
  Wi-Fi networks keep devices apart.
- For a phone on USB, `adb forward tcp:8770 tcp:8770` makes it reachable at
  `http://127.0.0.1:8770/mcp`, even in airplane mode.
- A 401 means the token is wrong, or the connection was removed.

## Serving stops with the screen off

Allow panorama to ignore battery optimisation: Settings > Permissions and notifications >
Battery usage. Some phones, ColorOS among them, also have their own background limits. Allow
panorama to run in the background there too.

How long ColorOS keeps serving with the screen off hasn't been measured beyond a few minutes.

## After a restart, nothing answers for a minute

panorama starts serving again once the phone is unlocked. On ColorOS, Android tells the app
about 50 seconds after the unlock.

## The icon in Android's settings is the old one

Android keeps its copy of an app's icon while the app's version number stays the same, as it does
between debug builds. Restart the phone to see the new icon.

## The camera's picture is black in a screenshot

Android hides the live camera from screenshots and screen recordings. The phone itself shows it.

## The download is refused for the server's certificate

`curl` answers `SSL certificate problem`, or on Windows `SEC_E_UNTRUSTED_ROOT`. This happens
when the release is on a Git server of your own whose certificate your computer doesn't trust.
A public address doesn't have the problem.

Give `curl` that server's certificate, as a file, with `--cacert`:

```bash
curl --cacert server.pem -fLO <repo-url>/releases/download/panorama-v0.1.0/panorama-0.1.0.apk
curl --cacert server.pem -fLO <repo-url>/releases/download/panorama-v0.1.0/SHA256SUMS
```

Don't use `-k` in its place. It skips the check of the server, and then the sums prove
nothing: they would come from the same unchecked server as the app.
