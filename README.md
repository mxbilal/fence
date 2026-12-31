# Fence

Decide which apps on your Android phone may use the internet, separately for Wi-Fi and mobile data. And see and use your Mac or Windows laptop from the phone. Free, no ads, no Fence account, no root.

| For | Download | Steps |
| --- | --- | --- |
| Android phone (8 or newer) | [Fence.apk](https://github.com/mxbilal/fence/releases/latest/download/Fence.apk) | [1](#1-android-phone) |
| Mac | [Fence-on-Mac.zip](https://github.com/mxbilal/fence/releases/latest/download/Fence-on-Mac.zip) | [2](#2-mac) |
| Windows laptop | [Fence-on-Windows.zip](https://github.com/mxbilal/fence/releases/latest/download/Fence-on-Windows.zip) | [3](#3-windows-laptop) |
| iPhone, or a second Android | nothing | [5](#5-another-phone) |

You need only the phone app to start. The laptop and the other phone are extras.

<p>
  <img src="screenshots/apps.png" width="240" alt="Fence switched on, with a switch for every app">
  <img src="screenshots/laptop.png" width="240" alt="The Laptop tab with a laptop on the same Wi-Fi">
  <img src="screenshots/iphone.png" width="240" alt="The Fence page on an iPhone with made-up SMS and calls">
</p>

## What it does

- **Apps**: switch the internet on or off per app, for Wi-Fi and mobile data separately
- **Insights**: screen time, unlocks, battery, signal, which app used the camera or microphone, and which blocked apps keep trying to connect
- **Ad block**: point the whole phone at a DNS server that refuses ad and tracker addresses
- **Inbox** (full version): keep messages that get deleted, search old notifications, and hide the ones you don't want. It can be locked with a fingerprint
- **Drop**: open the phone's photos, files and info in any browser on the same Wi-Fi, and pass text and files both ways. With Fence on the laptop too, copy any number of photos there and paste them anywhere. You choose what is shared and allow each device yourself
- **Laptop**: its screen as live video with sound, with taps, scrolling and a keyboard, plus its photos, files, camera, volume, brightness and lock. Record that screen, find any file by name, open and close apps, restart it or shut it down, and copy text and pictures between the two. It can lock itself when you leave, and a Windows laptop can show its notifications on the phone. Back up new photos to it, send things to it from any app, and use the phone as a game controller or air mouse. At home, or from anywhere if you switch that on
- **Alerts on another phone** (full version): SMS and calls on the Android phone show up on your iPhone or a second Android, wherever it has internet

## Set it up

### 1. Android phone

1. Open the downloaded `Fence.apk`. Android asks you to allow installs from your browser. Allow it, then install. Play Protect may also warn you, because the app is not from the Play Store.
2. Open Fence and turn the switch on. Android asks to set up a VPN: that is how Fence blocks apps.
3. Switch an app off to block it everywhere, or use its Wi-Fi and mobile icons to block one network only.

**Two versions.** `Fence.apk` has the firewall, Insights, Laptop and Drop. [Fence-full.apk](https://github.com/mxbilal/fence/releases/latest/download/Fence-full.apk) adds the Inbox, SMS and calls on another phone, and using this phone's screen from a laptop. Those need access to SMS, notifications and the screen, and Google Play Protect may block a downloaded app that asks for it ("App blocked to protect your device"). Either one installs over the other and keeps your rules. If you had Fence before 0.11.1, that was the full version.

If Android calls the SMS or Notification access a "restricted setting", open Settings, Apps, Fence, the three-dot menu, then **Allow restricted settings**. Only the full version uses these.

### 2. Mac

1. Unzip `Fence-on-Mac.zip` and drag **Fence** to Applications.
2. Open it. The first time, macOS says it does not know who made it: open System Settings, Privacy & Security, scroll down and click **Open Anyway**. A small fence appears in the menu bar, and a page with a QR code opens.
3. On that page, click **Add a folder** for what the phone may open, and switch on what it may do.
4. On the phone, on the same Wi-Fi: open Fence, go to **Laptop**, tap **Scan the laptop's code** and scan it.
5. For the live screen, sound and pointer, switch on **See and use this Mac**. The page then shows what macOS still blocks. Click **Allow** next to it, and switch on **Fence** in the list that opens (not Terminal). If macOS wants to quit and reopen Fence, say yes. The camera is asked for the first time you look through it.

Click the fence in the menu bar to open the page again, to quit, or to let Fence start when you log in. After an update of Fence, macOS wants the permissions again: click **Allow** on the page once more.

### 3. Windows laptop

1. Right-click `Fence-on-Windows.zip`, choose **Extract All**, and open the new folder. It does not work from inside the zip.
2. Double-click **Fence**. If Windows warns you, choose **More info**, then **Run anyway**. If the firewall asks, allow **Private networks**.
3. A small fence appears next to the clock, and a page with a QR code opens. Click **Add a folder**, and switch on what the phone may do. Windows needs no other permission for the live screen.
4. On the phone, on the same Wi-Fi: open Fence, go to **Laptop**, tap **Scan the laptop's code** and scan it.

Right-click the fence next to the clock to open the page again, to quit, or to let Fence start when you log in.

### 4. Reach a laptop from outside

Do this at home, for each laptop. The phone needs nothing extra.

1. Install [Tailscale](https://tailscale.com/download) on the laptop and sign in with your own account, the same one on every laptop.
2. On Fence's page, switch on **Reach this Mac** (or PC) **from anywhere**. If it shows an **Allow it** link, open it and approve.
3. Below that, choose what works from outside: **Files**, **Screen and controls**, **Camera**, and **Your Android**.
4. Switch on **Keep this Mac** (or PC) **awake**, and leave the laptop plugged in with the lid open.
5. Wait for **Ready**. Then open **Laptop** on the phone once while it is still on the home Wi-Fi. That is how it learns the way.
6. Outside, open **Laptop**, tap **Connect** and use your fingerprint or PIN.

After a restart, somebody has to log in on the laptop and start Fence there again. Tailscale has not been tried with Fence on Windows yet.

**Your Android from anywhere.** With **Your Android** on, switch on **From anywhere** in Drop on the phone and tap **Add a device**. Scan that code with an iPhone or another laptop, or send it the link. It then opens the phone's photos and files on any network, for as long as the laptop at home runs.

### 5. Another phone

**Photos, files and board.** On the same Wi-Fi, switch on **Drop** on the first phone and scan its code with the other phone's camera. Tap **Ask to connect** there and **Allow** on the first phone. With Fence on both, they also find each other under "Other phones with Drop on".

**SMS and calls**, wherever the other phone has internet. The phone with the SIMs needs the full version of Fence. The other one, iPhone or Android, uses a page instead of an app.

1. On the phone with the SIMs: Fence, **Drop**, **Set up** under Your other phone. It shows a code.
2. Scan it with the other phone's camera. On an iPhone tap Share in Safari, then **Add to Home Screen**, and open Fence from there. On an Android stay in Chrome.
3. Tap **Turn on alerts**. It shows a code of its own.
4. On the first phone tap **Scan its code** and scan that.

Replying, and answering or declining a call, work while both phones are on the same Wi-Fi and Drop is on. The sound of a call stays on the Android phone, because Android lets no app send it elsewhere.

### On the laptop's screen

Open **Laptop** and tap **Its screen**.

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
| "The laptop does not answer" at home | Is there a fence in the menu bar or next to the clock, and are both on the same Wi-Fi? On Windows, also allow Fence in the firewall for private networks |
| "The laptop does not answer" outside | Is the laptop awake and online? If it was set up just now, open Laptop at home once more. A new address can take ten minutes |
| The laptop's screen is coarse or has no sound outside | The way there is slow, so Fence sends less instead of falling behind. It gets sharper again when nothing moves |
| "It has a new code" | Tap **Scan again** and scan the code on the laptop's page |
| A laptop you do not use any more | In **Laptop**, three dots, **Remove this laptop** |
| No picture, no sound, or taps do nothing | On a Mac, open Fence's page from the menu bar and click **Allow** at the top. Allowing Terminal does nothing for the app |
| No sound or video on Windows N | Install the Media Feature Pack in Settings, Optional features |
| Restart or Shut down does nothing on a Mac | macOS asks once whether Fence may control System Events. Say yes, or allow it in Privacy & Security, Automation |
| No notifications from the laptop | They come from Windows only, while Drop is on and both are on the same Wi-Fi |
| "App blocked to protect your device" | That is the full version. Use `Fence.apk`, which asks for less |
| A large photo pasted smaller than it is | Copy makes photos above 6 MB smaller so it is quick. Click **Copy full size** right after, or use Download |
| Android blocks SMS or Notification access | Settings, Apps, Fence, three-dot menu, **Allow restricted settings** |

## Good to know

- Fence uses Android's VPN slot, but there is no VPN server. Blocked apps are sent into a tunnel that goes nowhere; every other app connects as usual. It cannot run at the same time as another VPN app.
- Your rules and notifications stay on the phone. Fence sends SMS and calls elsewhere only if you connect another phone or allow a device to read them in Drop.
- Alerts are encrypted on the Android phone for that one other phone and go through Apple's or Google's push service, which cannot read them. The page there holds none of your messages on a server.
- Ad block is off until you turn it on. After that, the DNS provider you choose (AdGuard, Mullvad, Control D or your own) sees the site addresses your phone looks up. Letting Fence switch it for you needs one command from a computer; you can also set it by hand in Android's settings.
- Drop is off until you turn it on. A new device has to be allowed on the phone first, and deleting, SMS and controlling the phone each need their own permission. The plain address is not encrypted, so use the private link on Wi-Fi you don't trust.
- The laptop app shares nothing until you add a folder or switch something on, and only a click on the laptop can allow more. Run it only on a laptop that is yours.
- From outside, the connection goes through Tailscale Funnel, which passes it on encrypted and cannot read it. It is off until you turn it on, needs your fingerprint or PIN on the phone, and has a Stop button on the laptop.
- It cannot block ads inside YouTube, Instagram, Facebook, TikTok or X.

Fence is an early version, made by [Muhammad Bilal](https://mxbilal.vercel.app). Found a problem? [Open an issue](https://github.com/mxbilal/fence/issues).

Libraries used by the app are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
