# Fence

Decide which apps on your Android phone may use the internet, separately for Wi-Fi and mobile data. And see and use your Mac or Windows laptop from the phone. Free, no ads, no Fence account, no root.

| For | Download | Steps |
| --- | --- | --- |
| Android phone (8 or newer) | [Fence.apk](https://github.com/mxbilal/fence/releases/latest/download/Fence.apk) | [1](#1-android-phone) |
| Mac | [Fence-on-Mac.zip](https://github.com/mxbilal/fence/releases/latest/download/Fence-on-Mac.zip) | [2](#2-mac) |
| Windows laptop | [Fence-on-Windows.zip](https://github.com/mxbilal/fence/releases/latest/download/Fence-on-Windows.zip) | [3](#3-windows-laptop) |
| iPhone | nothing | [5](#5-iphone) |

You need only the phone app to start. The laptop and the iPhone are extras.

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
- **Your laptop**: its screen live on the whole phone, with taps, scrolling and a keyboard, plus its photos, files, volume, brightness and lock. At home, or from anywhere if you switch that on
- **iPhone alerts**: SMS and calls on the Android phone show up on your iPhone, wherever it has internet

## Set it up

### 1. Android phone

1. Open the downloaded `Fence.apk`. Android asks you to allow installs from your browser. Allow it, then install. Play Protect may also warn you, because the app is not from the Play Store.
2. Open Fence and turn the switch on. Android asks to set up a VPN: that is how Fence blocks apps.
3. Switch an app off to block it everywhere, or use its Wi-Fi and mobile icons to block one network only.

If Android calls the SMS or Notification access a "restricted setting", open Settings, Apps, Fence, the three-dot menu, then **Allow restricted settings**. You only need these for Money, Inbox and the iPhone alerts.

### 2. Mac

1. Unzip `Fence-on-Mac.zip` in Downloads.
2. Open Terminal and run the line below. If macOS offers to install its command line tools, accept, then run it again.

   ```bash
   python3 ~/Downloads/Fence-on-Mac/fence-laptop.py
   ```

3. A page with a QR code opens. On it, click **Add a folder** for what the phone may open, and switch on what it may do.
4. On the phone, on the same Wi-Fi: open Fence, go to **Drop**, tap **Scan the laptop's code** and scan it.
5. For the live screen, switch on **See and use this Mac**. macOS wants your permission once, in System Settings, Privacy & Security. Allow the app you ran the line in, usually Terminal, in two lists: **Screen & System Audio Recording**, and **System & App Protection Override** (called Accessibility before macOS 27). Then start the program again.

Keep the Terminal window open. Closing it stops Fence on the Mac.

### 3. Windows laptop

1. Install [Python](https://www.python.org/downloads/windows/).
2. Right-click `Fence-on-Windows.zip`, choose **Extract All**, and open the new folder. It does not work from inside the zip.
3. Double-click **Fence on this PC**. If Windows warns you, choose **More info**, then **Run anyway**. If the firewall asks, allow **Private networks**.
4. A page with a QR code opens. Click **Add a folder**, and switch on what the phone may do. **See and use this PC** is for the live screen; Windows needs no other permission for it.
5. On the phone, on the same Wi-Fi: open Fence, go to **Drop**, tap **Scan the laptop's code** (or **Add another laptop**) and scan it.

Keep the black window open. Closing it stops Fence on the laptop.

### 4. Reach a laptop from outside

Do this at home, for each laptop. The phone needs nothing extra.

1. Install [Tailscale](https://tailscale.com/download) on the laptop and sign in with your own account, the same one on every laptop.
2. On Fence's page, switch on **Reach this Mac** (or PC) **from anywhere**. If it shows an **Allow it** link, open it and approve.
3. Below that, choose what works from outside: **Files**, and **Screen and controls**.
4. Switch on **Keep this Mac** (or PC) **awake**, and leave the laptop plugged in with the lid open.
5. Wait for **Ready**. Then open **Drop** on the phone once while it is still on the home Wi-Fi. That is how it learns the way.
6. Outside, open the laptop in Drop, tap **Connect** and use your fingerprint or PIN.

After a restart, somebody has to log in on the laptop and start Fence there again. Tailscale has not been tried with Fence on Windows yet.

### 5. iPhone

The iPhone shows the SMS and calls of the Android phone. It uses a page instead of an app.

1. On the Android phone: Fence, **Drop**, **Set up** under Your iPhone. It shows a code.
2. Scan it with the iPhone's camera. In Safari tap Share, then **Add to Home Screen**.
3. Open Fence from the Home Screen and tap **Turn on alerts**. It shows a code of its own.
4. On the Android phone tap **Scan the iPhone** and scan that.

Replying, and answering or declining a call, work while both phones are on the same Wi-Fi and Drop is on. The sound of a call stays on the Android phone, because Android lets no app send it elsewhere.

### On the laptop's screen

In Drop, open the laptop and tap **Use it from here**.

| Finger | Does |
| --- | --- |
| Tap, or tap twice | Click, or open |
| Hold, or tap with two fingers | Right click |
| Hold, then move | Drag or select |
| Move one finger | Scroll |
| Pinch | Zoom. One finger then moves the picture, two scroll |

### When something does not work

| You see | Try |
| --- | --- |
| "The laptop does not answer" at home | Is the program running, and are both on the same Wi-Fi? On Windows, also allow Python in the firewall for private networks |
| "The laptop does not answer" outside | Is the laptop awake and online? If it was set up just now, open Drop at home once more. A new address can take ten minutes |
| "The laptop has a new code" | Scan the code on its page again |
| No picture, or taps do nothing | On a Mac, the two permissions in step 2. Then start the program again |
| The Windows window asks for Python | Install it, then double-click the file again |

## Good to know

- Fence uses Android's VPN slot, but there is no VPN server. Blocked apps are sent into a tunnel that goes nowhere; every other app connects as usual. It cannot run at the same time as another VPN app.
- Your rules, notifications and bank messages stay on the phone. Fence sends SMS and calls elsewhere only if you connect an iPhone or allow a device to read them in Drop.
- iPhone alerts are encrypted on the Android phone for that one iPhone and go through Apple's push service, which cannot read them. The page on the iPhone holds none of your messages on a server.
- Ad block is off until you turn it on. After that, the DNS provider you choose (AdGuard, Mullvad, Control D or your own) sees the site addresses your phone looks up. Letting Fence switch it for you needs one command from a computer; you can also set it by hand in Android's settings.
- Drop is off until you turn it on. A new device has to be allowed on the phone first, and deleting, SMS and controlling the phone each need their own permission. The plain address is not encrypted, so use the private link on Wi-Fi you don't trust.
- The laptop program is plain Python that you can read. It shares nothing until you add a folder or switch something on, and only a click on the laptop can allow more. Run it only on a laptop that is yours.
- From outside, the connection goes through Tailscale Funnel, which passes it on encrypted and cannot read it. It is off until you turn it on, needs your fingerprint or PIN on the phone, and has a Stop button on the laptop.
- It cannot block ads inside YouTube, Instagram, Facebook, TikTok or X.

Fence is an early version, made by [Muhammad Bilal](https://mxbilal.vercel.app). Found a problem? [Open an issue](https://github.com/mxbilal/fence/issues).

Libraries used by the app are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
