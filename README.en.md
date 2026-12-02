<div align="center">

<img src="docs/banner-animated.webp" alt="Projet GPS — Every road, every vehicle size. Motorhome, motorbike, car, truck, Europe and ferries">

**The navigation app that knows your vehicle: its height, weight, emission sticker and breaks.**

[🇫🇷 Français](README.md) · **🇬🇧 English**

[![Version](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FJulhid%2Fprojet-gps-releases%2Fmain%2Flatest.json&query=%24.versionName&label=version&color=1D4E9E)](#download)
[![Android 8.0+](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white)](#installation)
[![Android Auto](https://img.shields.io/badge/Android%20Auto-compatible-1D4E9E?logo=androidauto&logoColor=white)](#android-auto)
[![Web app](https://img.shields.io/badge/web%20app-open-FFCD1C?logo=googlechrome&logoColor=black)](https://projet-gps-lab.julhid.workers.dev)
[![Beta](https://img.shields.io/badge/status-beta-orange)](#before-you-drive)

[**Download**](#download) · [🌐 Overview](https://projet-gps-lab.julhid.workers.dev/decouvrir) · [Changelog (FR)](CHANGELOG.md) · [Report a problem](https://github.com/Julhid/projet-gps-releases/issues/new)

<img src="docs/screenshots/sur-la-route.jpg" width="260" alt="Projet GPS: a motorhome route with elevation and fuel">

</div>

> [!NOTE]
> The app itself is in French for now.

## Download

<div align="center">

[![Download the Android app](https://img.shields.io/badge/Download-Android%20(APK)-1D4E9E?style=for-the-badge&logo=android&logoColor=white)](https://github.com/Julhid/projet-gps-releases/raw/main/apk/ProjetGPS-0.61.apk)
[![Open the web app](https://img.shields.io/badge/No%20install-web%20app-FFCD1C?style=for-the-badge&logo=googlechrome&logoColor=black)](https://projet-gps-lab.julhid.workers.dev)

<sub>Version 0.61 · Android 8.0 or later · ARM phones (32 and 64-bit) · 27 MB</sub>

</div>

The web app runs in any phone or computer browser and can be added to the home screen. The Android app adds screen-off guidance, the phone's voice, dictation, Android Auto, shortcuts and a home-screen widget.

## Screenshots

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/choix-vehicule.jpg" width="200" alt="Vehicle choice at startup"><br><sub>What are you driving?</sub></td>
    <td align="center"><img src="docs/screenshots/accueil.jpg" width="200" alt="Home"><br><sub>Home</sub></td>
    <td align="center"><img src="docs/screenshots/trajet.jpg" width="200" alt="Route sized for a motorhome"><br><sub>Route for your size</sub></td>
    <td align="center"><img src="docs/screenshots/sur-la-route.jpg" width="200" alt="Elevation, fuel, wind"><br><sub>On the road</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/guidage.jpg" width="200" alt="Day guidance"><br><sub>Guidance</sub></td>
    <td align="center"><img src="docs/screenshots/guidage-nuit.jpg" width="200" alt="Night guidance"><br><sub>Night guidance</sub></td>
    <td align="center"><img src="docs/screenshots/ferry.jpg" width="200" alt="Ferry crossing to Corsica"><br><sub>Ferries</sub></td>
    <td></td>
  </tr>
</table>

## What it does

**Plan**
- Addresses, towns and places (parks, museums, restaurants…) in France and abroad, voice input.
- Two or three routes compared: fastest, shortest, no motorways.
- Trip cost: fuel at the prices of stations along the way, tolls estimated for your vehicle class.
- Up to 4 stops, overnight stops suggested from your driving hours, optional pre-departure checklist.
- Share a planned route as a link: whoever opens it gets the same trip.

**On the road**
- Vehicle size: low bridges, tunnels, weight and width limits found on the route, with a detour.
- French low-emission zones (ZFE) checked against your Crit'Air sticker, with their hours.
- Elevation, passes and steep descents; wind and gusts at departure; rain for motorbikes.
- Break reminders every two hours, rest areas, cheaper fuel stations on the way.
- Motorhome service areas along the route, with **community reviews** (rating, water, waste dump, power, quiet…).
- Ferries: crossings included, duration, operators and a price comparison, "avoid ferries" option.

**While driving**
- Voice instructions, motorway lanes, roundabouts, speed, community alerts.
- Passenger mode: find fuel, a bakery, toilets… and go there first without losing the destination.
- Voice commands, arrival time sharing, live tracking link, offline map, automatic night theme at sunset.

## Built around your vehicle

When it opens, the app asks what you are driving and only shows what matters for it. Even the position arrow takes its shape.

| Vehicle | What changes |
|---|---|
| 🚐 Motorhome, van | Height and weight checks, service areas and reviews, overnight stops, water and waste dump |
| 🚗🏕️ Car + caravan | Combined length and weight, crosswind, gradients, class 2 tolls |
| 🏍️ Motorbike | "Scenic route" without motorways, stricter wind, rain, larger controls |
| 🚗 Car | Simplest route, fuel or charging, low-emission zones |
| 🚛 Truck | Height and tonnage, rest areas with truck parking, class 3 tolls |

## Installation

1. Download `ProjetGPS-0.61.apk` with the button above.
2. Open it. Android asks you to allow installs from your browser or file manager: allow it for that source.
3. Start **Projet GPS**, allow location, then pick your vehicle.

## Updates

On startup (at most every 6 hours) the app reads [`latest.json`](latest.json) from this repository. When a newer version exists it offers **Update**, **Skip this version** or **Later**. The file is only downloaded from this repository, and Android asks you to confirm the install. You can also check from the menu: **Rechercher une mise à jour**.

## Android Auto

Plug in the phone and start a trip on it: guidance shows on the car screen with a real map, the next instruction, distance and arrival time. Route alerts (size limits, gradients, breaks, wind) appear there too.

> [!NOTE]
> Apps installed outside the Play Store must be allowed in Android Auto: **Android Auto settings → tap "Version" ten times → ⋮ menu → Developer settings → Unknown sources**.

## Before you drive

> [!WARNING]
> Projet GPS is a **beta**. Guidance is experimental: try it in simulation or as a passenger first. Vehicle-size, low-emission-zone and service-area data come from open databases (OpenStreetMap, French national ZFE database) that may be incomplete: **road signs always come first**.

## Privacy

No ads, no data resale, no mandatory account. Your garage, logbook, favourites and settings stay on the device unless you choose to back them up to an account. Map, routing and weather services only receive the positions or addresses they need. Full details (French): [privacy policy](https://projet-gps-lab.julhid.workers.dev/confidentialite.html).

## What's in this repository

| Item | Purpose |
|---|---|
| `apk/` | Android install files (signed test builds) |
| `latest.json` | Latest version, read by the app to offer updates |
| `CHANGELOG.md` | What's new in each version (French) |
| `docs/` | Banner, logo and screenshots |

The application source code is not published here.

<div align="center">
<sub>Maps © OpenStreetMap contributors · OpenFreeMap · IGN Géoplateforme · openrouteservice</sub>
</div>
