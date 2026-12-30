<div align="center">

# SealView

**The screen your BYD deserved.**

A new interface for the centre screen of BYD cars: a 3D view of your route, the map behind the wheel, and climate, seats, energy, radio and apps in one place.<br>
Free, in beta, made by one BYD owner.

[![Newest beta](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fsealview.app%2Fapi%2Fv2%2Fstable&query=%24.tag&label=newest%20beta&color=3f6bff)](https://sealview.app/changelog/?from=github)
[![Price: free](https://img.shields.io/badge/price-free-2ea44f)](https://sealview.app/?from=github)
[![Android 7+](https://img.shields.io/badge/Android-7%2B%20%C2%B7%20arm64-3ddc84?logo=android&logoColor=white)](#install)
[![Discord](https://img.shields.io/badge/Discord-join-5865F2?logo=discord&logoColor=white)](https://sealview.app/discord)
[![Telegram](https://img.shields.io/badge/Telegram-join-26A5E4?logo=telegram&logoColor=white)](https://sealview.app/telegram)

### [⬇ Get SealView](https://sealview.app/portal/?from=github#signup)

[Website](https://sealview.app/?from=github) · [Install guide](https://sealview.app/install/?from=github) · [Which cars](https://sealview.app/compatibility/?from=github) · [What is new](https://sealview.app/changelog/?from=github) · [Help](https://sealview.app/help/?from=github)

[Română](https://sealview.app/ro/?from=github) · [Русский](https://sealview.app/ru/?from=github)

<img src="images/driving.jpg" alt="SealView while driving: the road in 3D on the left, the map with the route on the right" width="900">

</div>

## What it does

- **The road ahead in 3D.** Your car on the streets of your route, with the lane to take, the next crossing and the turn after it. Five looks.
- **The map behind the wheel.** The map and the next turn on the instrument cluster too.
- **Five parked screens.** Lumina, Horizon, Sport, Director and Pigment, with your car in its own colour.
- **The car's controls.** Climate, seats, windows, energy, ambient light, drive modes. What works depends on the model.
- **Radio and music.** FM, online radio, and what your phone is playing.
- **Updates over the air.** You install it by hand once; after that it updates itself, usually with a small download.

<table>
  <tr>
    <td><img src="images/lumina.jpg" alt="Lumina, a parked screen: battery in blue, fuel in orange"></td>
    <td><img src="images/horizon.jpg" alt="Horizon, a parked screen with a road to the mountains"></td>
  </tr>
  <tr>
    <td><img src="images/sport.jpg" alt="Sport, a parked screen in red"></td>
    <td><img src="images/pigment.jpg" alt="Pigment, a parked screen in the colour of the car"></td>
  </tr>
  <tr>
    <td><img src="images/cluster.jpg" alt="The map and the next turn on the instrument cluster"></td>
    <td><img src="images/record.jpg" alt="Music as a record on the left while driving, the map on the right"></td>
  </tr>
  <tr>
    <td><img src="images/energy.jpg" alt="The energy panel: the battery inside the car"></td>
    <td><img src="images/ambient.jpg" alt="The ambient light panel"></td>
  </tr>
</table>

## Will it run on my BYD?

| Model | SealView |
|---|---|
| **Seal U DM-i** (also sold as Sealion 6) | ✅ Tested: every public beta runs in this car first. Right-hand drive is not tested |
| **Seal U EV** | ✅ Runs |
| **Song Plus EV, Song Plus DM-i** | ✅ Runs |
| **Atto 2, Atto 3** | ✅ Runs |
| **Sealion 7 (China)** | ✅ Runs |
| **Sealion 7 (global)** | 🟡 In testing, in one owner's car. Its head unit is a different one: some functions work, others do not yet |
| Seal, Seal 6 DM-i, Dolphin, Dolphin Surf, Han, Tang | ⚪ Not tested yet |

Not every function has been tried on every model, and the software version of the head unit matters too. [The full list](https://sealview.app/compatibility/?from=github)

## Install

**Your car needs:**

- a head unit that accepts apps from outside BYD's store. On many cars this is locked, and we cannot unlock it for you;
- wireless debugging (ADB) switched on in the head unit's developer settings;
- an internet connection: the car's SIM or your phone's hotspot.

**The steps**, about ten minutes, parked:

1. [Create a free account](https://sealview.app/portal/?from=github#signup) and confirm your e-mail. The download and your activation code are inside.
2. Download the APK from your account. It always gives you the right version.
3. Install it on the head unit, the way your car installs apps from outside the store.
4. Open SealView, tick **Always allow** when Android asks about debugging, and type your code.

<details>
<summary><b>The car refuses the file? Install it from a computer</b></summary>

<br>

Connect the computer to the same Wi-Fi as the car, with [Android platform-tools](https://developer.android.com/tools/releases/platform-tools) installed. The car's IP address is in its Wi-Fi settings.

```sh
adb connect CAR_IP:5555
adb install -r sealview.apk    # the name of the file you downloaded
```

Tap **Allow** on the car's screen when it asks.

</details>

<details>
<summary><b>Check that the file is the real one</b></summary>

<br>

The SHA-256 of the file must be the one shown in your account. GitHub shows it next to each file too.

```sh
shasum -a 256 sealview.apk                  # macOS, Linux
certutil -hashfile sealview.apk SHA256      # Windows
```

Download SealView only from [sealview.app](https://sealview.app/?from=github) or from this repository.

</details>

> [!WARNING]
> You change the car's settings yourself and at your own risk; BYD or your dealer may treat them as a modification. While wireless debugging is on, a device on the same Wi-Fi can reach the head unit: keep the car off public Wi-Fi.

SealView does not flash firmware. To go back, uninstall it like any app: BYD's own screens are still there.

## Which file do I take?

This repository holds the builds that the app and the website download. [All the releases are here](https://github.com/unixvik/byd-ui-releases/releases), but the easiest way is [your account](https://sealview.app/portal/?from=github).

| File | What it is |
|---|---|
| `…-cr-….apk` | **The app.** The only file you install |
| `….apk.from-NNN.delta` | A small update from build NNN. The app takes it by itself |
| `paints-…` | Pictures of the car in its colours. The app takes them by itself |

> [!IMPORTANT]
> Take the version in the **newest beta** badge at the top of this page. A build with a higher number is still being tried, sometimes in a single car, and the mark "Latest" on GitHub may point to an old one.

## Who makes it

I'm Silviu. I drive a BYD Seal U DM-i in Bucharest and wanted its screen to do more, so I started building the one I wanted to use every day. Every public beta runs in my own car first. [Why I built it](https://sealview.app/about/?from=github)

**Something does not work, or you have a car that is not on the list?** Tell me on [Discord](https://sealview.app/discord) or [Telegram](https://sealview.app/telegram): your model, the head unit's software version and what you see. A photo helps. Please hide your activation code, plate and VIN.

The source code is not public; this repository is for the builds.

---

<sub>SealView is an independent app. It is not made, approved or supported by BYD. BYD, Seal and DiLink are trademarks of their owners. The 3D road and the map are illustrations drawn from map data and can be wrong or out of date. They show no other cars, people or obstacles and are not a driver assistance system. Keep your eyes on the road. Map data © Mapbox, © OpenStreetMap. · <a href="https://sealview.app/privacy/">Privacy</a> · <a href="https://sealview.app/terms/">Terms</a></sub>
