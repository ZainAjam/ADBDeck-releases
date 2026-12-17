# ADB Deck

ADB Deck is a Windows app for managing Android and Android TV devices with Google's Android Debug Bridge (adb). Connect over USB, Wi-Fi/Ethernet, or through a relay at another location, then run the same action on many devices at once.

## Download

Get the latest installer from [Releases](https://github.com/ZainAjam/ADBDeck-releases/releases/latest). It installs for the current user; ADB Deck Relay is an optional component.

The installer is signed with a self-signed certificate (publisher "Zain Ajam"), so Windows still shows an unknown-publisher warning, and Windows 11 Smart App Control will block it.

## Requirements

- Windows 10 or 11
- Google's platform-tools (adb): `winget install Google.PlatformTools`

## Features

- Live device list with search, filters, grouping and sorting
- Install APKs, push and pull files, run adb commands and device scripts
- Command templates with fill-in values, and quick-action buttons
- Screen mirroring (with scrcpy, installed separately)
- **Monitor app updates**: watch a GitHub repository's releases and install newer APKs on chosen devices on a schedule. **ADB Deck Updater**, a taskbar app, runs the schedules even when ADB Deck is closed
- Back up and restore your settings, choosing what to include
- **ADB Deck Relay**, a tray app for a PC at another site: pair it with a one-time PIN, no VPN needed

## Privacy

ADB Deck collects nothing.

This repository holds releases only, not the app's source code.
