# Fence

Decide which apps on your Android phone may use the internet, separately for Wi-Fi and mobile data. Free, no ads, no account, no root.

**[Download the APK](https://github.com/mxbilal/fence/releases/latest)** (Android 8 or newer)

<p>
  <img src="screenshots/apps.png" width="240" alt="Fence with three apps cut off from the internet">
  <img src="screenshots/drop.png" width="240" alt="The Drop tab, where a laptop or an iPhone is connected">
  <img src="screenshots/iphone.png" width="240" alt="The Fence page on an iPhone with made-up SMS and calls">
</p>

## What it does

- **Apps**: switch the internet on or off per app, for Wi-Fi and mobile data separately
- **Insights**: screen time, unlocks, battery, signal, which app used the camera or microphone, and which blocked apps keep trying to connect
- **Ad block**: point the whole phone at a DNS server that refuses ad and tracker addresses
- **Inbox**: keep messages that get deleted, search old notifications, and hide the ones you don't want. It can be locked with a fingerprint
- **Money**: reads transaction SMS from Pakistani banks and wallets and turns them into a spending list
- **Drop**: open the phone's photos, files and info in any browser on the same Wi-Fi, and pass text and files both ways. You choose what is shared and allow each device yourself
- **iPhone alerts**: SMS and calls on the Android phone show up on your iPhone, wherever it has internet

## Install

1. On the phone, download the `.apk` from the [latest release](https://github.com/mxbilal/fence/releases/latest) and open it.
2. Android asks you to allow installs from your browser. Allow it, then install. Play Protect may also warn you, because the app is not from the Play Store.
3. Open Fence and turn the switch on. Android asks to set up a VPN: that is how Fence blocks apps.

If Android calls the SMS permission a "restricted setting", open Settings, Apps, Fence, the three-dot menu, then **Allow restricted settings**. You only need it for Money and for the iPhone alerts. The same step helps when Android blocks Notification access for Inbox.

## Connect an iPhone

The APK is for Android only. The iPhone uses a small page on its Home Screen instead.

1. On the Android phone, open Fence, go to Drop, and tap **Set up** under Your iPhone.
2. Scan the code with the iPhone's camera. In Safari, tap Share, then **Add to Home Screen**.
3. Open Fence from the Home Screen and tap **Turn on alerts**. It shows a code.
4. On the Android phone, tap **Scan the iPhone** and scan it.

Replying, and answering or declining a call, work while both phones are on the same Wi-Fi and Drop is on. The sound of a call stays on the Android phone, because Android lets no app send it elsewhere.

## Good to know

- Fence uses Android's VPN slot, but there is no VPN server. Blocked apps are sent into a tunnel that goes nowhere; every other app connects as usual. It cannot run at the same time as another VPN app.
- Your rules, notifications and bank messages stay on the phone. Fence sends SMS and calls elsewhere only if you connect an iPhone or allow a device to read them in Drop.
- iPhone alerts are encrypted on the Android phone for that one iPhone and go through Apple's push service, which cannot read them. The page on the iPhone holds none of your messages on a server.
- Ad block is off until you turn it on. After that, the DNS provider you choose (AdGuard, Mullvad, Control D or your own) sees the site addresses your phone looks up. Letting Fence switch it for you needs one command from a computer; you can also set it by hand in Android's settings.
- Drop is off until you turn it on. A new device has to be allowed on the phone first, and deleting, SMS and controlling the phone each need their own permission. The plain address is not encrypted, so use the private link on Wi-Fi you don't trust.
- Seeing a laptop's files on the phone needs a small program on the laptop that is not published yet.
- It cannot block ads inside YouTube, Instagram, Facebook, TikTok or X.

Fence is an early version, made by [Muhammad Bilal](https://mxbilal.vercel.app). Found a problem? [Open an issue](https://github.com/mxbilal/fence/issues).

Libraries used by the app are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
