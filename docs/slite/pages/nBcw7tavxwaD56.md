# AirBridge overview

AirBridge is a macOS command-line service, written in Rust, that bridges **macOS AirDrop** and **Android Quick Share**. The Android phone appears in Finder's AirDrop window, and the Mac appears in the phone's Quick Share sheet. Nothing is installed on the phone: it uses the Quick Share built into Google Play Services and Samsung One UI.

- Repository: `sunkaramahesh09/airbridge` (GPL-3.0)
- Current version: 2.0.1
- Runs on: macOS only (it uses AWDL, mDNSResponder, launchd and AppleScript dialogs)

## What it does

| Direction | What the user does | What AirBridge does |
|---|---|---|
| Mac → Android | Drags files onto the phone in Finder's AirDrop window, then taps Accept on the phone | Pretends to be an AirDrop device for each phone it can reach, receives Finder's upload, and sends the files to the phone over Quick Share |
| Android → Mac | Shares from the phone with Quick Share and picks the Mac | Receives the transfer as a Quick Share device, asks on the Mac (device name, file list, PIN) and saves the files to `~/Downloads` (or `--download-dir`) |

## How the pieces fit

```
Finder AirDrop ──HTTPS over AWDL──▶ AirBridge "AirDrop device" (one per phone)
                                          │
                                          ▼  Quick Share (rqs_lib)
                                    Android phone, Quick Share sheet
```

The binary (`src/main.rs`) ties these modules together:

- **Lifecycle** (`lifecycle.rs`): watches whether AirDrop is on, so the bridge only runs while it is.
- **Discovery** (`discovery.rs`, `hotspot.rs`, `qr.rs`, `names.rs`): finds Quick Share phones on the same Wi-Fi or on the phone's hotspot, and remembers their names.
- **AirDrop side** (`bonjour.rs`, `airdrop.rs`, `archive.rs`, `tls.rs`): advertises each phone in Finder and receives AirDrop uploads.
- **Quick Share side**: the `rqs_lib` library (from the rquickshare project) sends and receives Quick Share transfers.

Each area has its own page in this channel.

## Connection modes

| Mode | How it works |
|---|---|
| 1. Same Wi-Fi | Finds the phone by multicast mDNS on the local network |
| 2. Phone hotspot | When the Mac is on the phone's hotspot, asks the gateway directly (unicast DNS-SD to port 5353), because Android tethering drops multicast |

A third mode, for phones on a different network, is in progress (see below).

## On-demand lifecycle

The installer registers a launchd agent (`com.sunkaramahesh.airbridge`) that starts AirBridge when macOS reports that AirDrop changed (`DiscoverableModeChanged`, `FinderAirDropChanged`). If AirDrop is off when AirBridge starts, it waits for AirDrop to come on. When AirDrop is turned off, AirBridge stops its listeners and advertisements and exits, so it uses nothing in the background until launchd starts it again. `--always-on` keeps it running regardless.

## Commands

| Command | What it does |
|---|---|
| `airbridge` | Runs the bridge (normally started by launchd) |
| `airbridge start` / `stop` | Loads or unloads the launchd agent; `stop` also ends running AirBridge processes |
| `airbridge status` | Shows whether it is running, the AirDrop mode, whether Finder's AirDrop window is open, and the AWDL state |
| `airbridge doctor` | Shows the AirDrop mode, whether Finder's AirDrop window is open, the AWDL state, and the current gateway (and whether it looks like a phone hotspot) |
| `airbridge qr` | Prints a QR code to scan on a phone that doesn't show up on its own |
| `--auto-accept` | Accepts incoming Quick Share files without asking |
| `--download-dir <path>` | Where incoming files are saved (default `~/Downloads`) |
| `--always-on` | Keeps running when AirDrop is turned off |
| `-V`, `--version` | Prints the version |

## Where it keeps things

- `~/Library/Application Support/airbridge/`: TLS identity (`cert.pem`, `key.pem`), QR key (`qr.key`), `names.tsv` (remembered phone names)
- `~/Library/Caches/airbridge/`: temporary space for AirDrop uploads before they are sent to the phone
- `~/Library/LaunchAgents/com.sunkaramahesh.airbridge.plist`: the launchd agent

## Planned / in progress

- **Mode 3, BLE desk proximity (in progress):** finding a phone on the same desk over Bluetooth Low Energy, for when the Mac and phone are on different networks. A scanner and beacon parser are in `ble.rs`; connecting it to Bluetooth and to the transfer path is in progress.
- **Send files from `airbridge qr` (planned):** `airbridge qr <file>...` will send the files as soon as the phone has scanned the code.
- **More `doctor` checks (planned):** `airbridge doctor` will also check same-Wi-Fi discovery and the Bluetooth scanner.
- **Update notice (in progress):** telling the user when a newer release is out. The version check is in `update.rs`.

## Change history

- 2026-12-07 · Other: Overview of the phone transfer app, for sending files from Mac to Android.
