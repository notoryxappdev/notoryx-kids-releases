# NOTORYX Kids downloads

**Off-grid messaging made for kids, over your MeshCore LoRa radio.** Part of the **NOTORYX** off-grid communications family. **No Towers. No Limits.**

This repository hosts NOTORYX Kids builds for Android. Get the latest from **[Releases](../../releases)**.

> **Test builds.** NOTORYX Kids passes its automated tests but hasn't been tested with real radios yet. Don't make it a child's only way to call for help.

<p align="center">
  <img src="images/home.png" width="180" alt="Home: I'm OK, Talk to family and Help buttons">
  <img src="images/family.png" width="180" alt="My family: only the people a grown-up chose">
  <img src="images/chat.png" width="180" alt="Chat with Mom: big bubbles and one-tap phrases">
  <img src="images/help.png" width="180" alt="Help is being sent, with an I'm safe now button">
</p>

## What it does

- **Three big buttons:** *I'm OK*, *Talk to family* and *Help!* (hold for 3 seconds, so it doesn't go off by accident).
- **Family only.** A grown-up picks up to 6 people. The kids screens show and message only them: no public channels and no node lists.
- **One-tap phrases** like "Come get me" and "I'm home", and plain words for what happened: *Sending…*, *Sent*, *They got it!* or *Didn't send. Tap to try again*.
- **Grown-up PIN.** Pairing the radio, choosing family and all the NOTORYX Core tools sit behind a 4-digit PIN.

## Install on Android

You need an ARM64 Android phone and a MeshCore companion radio.

**Easiest: get updates automatically with [Obtainium](https://obtainium.imranr.dev/).** On your phone, install Obtainium, then tap the badge below. It adds NOTORYX Kids and tells you when a new build is out.

<p><a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22com.notoryx.kids%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2Fnotoryxappdev%2Fnotoryx-kids-releases%22%2C%22author%22%3A%22notoryxappdev%22%2C%22name%22%3A%22NOTORYX%20Kids%22%2C%22additionalSettings%22%3A%22%7B%5C%22includePrereleases%5C%22%3Atrue%2C%5C%22apkFilterRegEx%5C%22%3A%5C%22arm64-v8a%5C%5C%5C%5C.apk%24%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Atrue%7D%22%7D"><img src="images/badge_obtainium.png" width="161" alt="Get it on Obtainium"></a></p>

Or install the APK yourself:

1. On your phone, open the latest release and download the `.apk`.
2. Open the file. If Android asks, allow installs from your browser or file manager.
3. Open NOTORYX Kids and allow **Bluetooth**, **location** and **notifications** when asked.

It installs beside NOTORYX Core as a separate app. Newer versions install over older ones and keep your data.

## Set it up (grown-ups)

1. Tap the lock at the top right and make a 4-digit PIN.
2. Tap the radio row and pair your MeshCore radio.
3. Under **Family**, tick up to 6 people. They need to be contacts on the radio already.

## Check your download

Each release has a `SHA256SUMS.txt`. Android signing certificate SHA-256:

`8ab58329f402a0b5146734f2014ce31415a35cf5c9c1e8cc2563d77f7fdd806e`

**Report a problem:** [open an issue](../../issues).

## About

NOTORYX Kids is an independent community app. It is not an official MeshCore app and doesn't imply endorsement by MeshCore; see [meshcore.io](https://meshcore.io/). It builds on the open-source [MeshCore Open](https://github.com/zjs81/meshcore-open) project (MIT). License text and third-party notices are in the app's **Open source licenses** screen.
