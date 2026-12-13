# Altalaya — Community map of viewpoints

> This repository is the Altalaya mobile app: the map-first interface, the dark visual system, and the golden-hour tools.

[Live site](https://www.altalaya.app) · [Google Play](https://play.google.com/store/apps/details?id=com.altalaya.app)

## Overview

A custom mobile app built for Altalaya, a community map of outdoor viewpoints. Breaking away from generic hiking apps and template-based outdoor tools, this project features a calm, dark interface. The experience relies on a night palette, sun-warm accents, and a map-first layout that puts the horizon — and the light — front and center.

## Tech stack

- **App:** Expo (React Native) + expo-router
- **Map:** react-native-maps
- **Data:** Supabase, TanStack Query, Zustand
- **Light:** SunCalc (golden hour, sun position)
- **Styling:** custom theme — night `#131313`, sun `#FF7A00`, peach `#FFB68B`
- **Ship:** EAS Build

## Key features

- **Dark map UI.** Night background, glass sheets, peach highlights. The map stays the product, not a chrome around it.
- **Community viewpoints.** Spots, photos, tags, clusters. Open a place, see the view, save it.
- **Arrive when the light is right.** Golden hour and sun azimuth on the spot, so timing is part of the place.
- **Add a spot in place.** Camera, location, then publish in the background.
- **Share a corner.** Deep links on `altalaya.app` open straight into a viewpoint.

## Visuals

### Golden hour

![Map viewpoint](Map.png)

![First page spot](Spot_1.png)

![Second page spot](Spot_2.png)

### Mark

![Altalaya icon](/icon.png)

## Run

```bash
pnpm install
pnpm start
```
