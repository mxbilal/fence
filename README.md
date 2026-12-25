# Fence

Decide which apps on your Android phone may use the internet, separately for Wi-Fi and mobile data. Free, no ads, no account, no root.

**[Download the APK](https://github.com/mxbilal/fence/releases/latest)** (Android 8 or newer)

<p>
  <img src="screenshots/apps.png" width="240" alt="Fence with four apps cut off from the internet">
  <img src="screenshots/insights.png" width="240" alt="Fence counting how often blocked apps tried to connect">
  <img src="screenshots/money.png" width="240" alt="Fence's spending list, made from a sample bank SMS">
</p>

## What it does

- **Apps**: switch the internet on or off per app, for Wi-Fi and mobile data separately
- **Profiles**: keep different rules for work, night or focus, and switch between them on a schedule
- **Insights**: see which apps keep trying to connect, including while the screen is off
- **Ad block**: point the whole phone at a DNS server that refuses ad and tracker addresses
- **Money**: reads transaction SMS from Pakistani banks and wallets and turns them into a spending list
- **Drop**: pass text and files between the phone and any browser on the same Wi-Fi

## Install

1. On the phone, download the `.apk` from the [latest release](https://github.com/mxbilal/fence/releases/latest) and open it.
2. Android asks you to allow installs from your browser. Allow it, then install. Play Protect may also warn you, because the app is not from the Play Store.
3. Open Fence and turn the switch on. Android asks to set up a VPN: that is how Fence blocks apps.

If Android calls the SMS permission a "restricted setting", open Settings, Apps, Fence, the three-dot menu, then **Allow restricted settings**. You only need it for Money.

## Good to know

- Fence uses Android's VPN slot, but there is no VPN server. Blocked apps are sent into a tunnel that goes nowhere; every other app connects as usual. It cannot run at the same time as another VPN app.
- Your rules, counts and bank messages stay on the phone. SMS access is optional and used only by Money.
- Ad block is off until you turn it on. After that, the DNS provider you choose (AdGuard, Mullvad, Control D or your own) sees the site addresses your phone looks up. Letting Fence switch it for you needs one command from a computer; you can also set it by hand in Android's settings.
- Drop is off until you turn it on. While it is on there is no password: anyone on the same Wi-Fi can read, add and delete what is on the board. Use it at home, not on public Wi-Fi.
- It cannot block ads inside YouTube, Instagram, Facebook, TikTok or X.

Fence is an early version, made by [Muhammad Bilal](https://mxbilal.vercel.app). Found a problem? [Open an issue](https://github.com/mxbilal/fence/issues).

Libraries used by the app are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
