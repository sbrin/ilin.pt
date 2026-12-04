---
layout: post
title: "OpenHue: Philips Hue controls in your Mac menu bar"
categories:
- Stuff
tags: [philips-hue, bluetooth, macos, swift, menubar, app]
summary: Native macOS menu bar app for Philips Hue Bluetooth lights without a Bridge
date: 2026-12-04
---

You sit at your desk with a Philips Hue light strip behind your monitor. To dim it before a call or turn it off at night, you grab your phone, unlock it, open the Hue app, wait for Bluetooth to reconnect, and tap through rooms. Buying a Hue Bridge and plugging it into your router to switch one desk light adds a whole box for a single button.

[OpenHue](https://github.com/sbrin/OpenHue) puts your Hue Bluetooth lights in the macOS menu bar. This native Swift app talks to Hue bulbs and light strips over CoreBluetooth without a Bridge or a phone.

<figure>
  <img src="/assets/img/openhue/menu-preview.png" alt="OpenHue dropdown menu in the macOS menu bar with Brightness, Color, and White sliders">
  <figcaption>OpenHue menu with light picker, Brightness, Color, and White temperature sliders.</figcaption>
</figure>

## Controls

Left-click the sun icon in the menu bar to turn the active light on or off. A solid sun shows the light is on; an outline sun shows it is off.

Right-click the icon to open the dropdown:

- **Light picker:** Switch between nearby Hue Bluetooth lights. OpenHue caches the scan for 60 seconds, showing your lights on click and refreshing in the background.
- **Sliders:** Adjust Brightness, Color, or White temperature (2000K to 6500K). OpenHue sends the command on mouse release, avoiding stutter during drags. Click **Pure** for neutral 4000K white.

The repo includes a standalone Python BLE script (`tools/hue_strip.py`) for terminal use and debugging. You can scan lights, read state, or set brightness and color from the shell.

## Install

Download `OpenHue-0.1.pkg` from [GitHub Releases](https://github.com/sbrin/OpenHue/releases) and run it to place `OpenHue.app` in `/Applications`. Because the installer lacks Apple notarization, open **System Settings -> Privacy & Security** and click **Open Anyway** if macOS blocks it. Launch OpenHue and allow Bluetooth access.

A new or factory-reset Hue light accepts Bluetooth pairing out of the box. If you paired the light to a phone or bridge, open the Philips Hue mobile app, go to **Settings -> Voice Assistants -> Amazon Alexa -> Make Discoverable**, and connect from your Mac.

- GitHub: [sbrin/OpenHue](https://github.com/sbrin/OpenHue)
- Latest release: [OpenHue v0.1](https://github.com/sbrin/OpenHue/releases/tag/v0.1)
