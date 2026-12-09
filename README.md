# Cosmo Mobilus — PoE Matter Adapter

A compact PoE-powered Matter adapter based on the ESP32-WROOM module with wired Ethernet.

## Overview

This board bridges a wired Ethernet network to the Matter smart home protocol. It is powered directly from the Ethernet cable via PoE (IEEE 802.3af), requiring no separate power supply.

## Hardware Stack

| Block | Component | Notes |
|---|---|---|
| MCU | ESP32-WROOM | Wi-Fi + BT, RMII Ethernet support |
| Ethernet PHY | LAN8720A | RMII, 10/100, ESP-IDF native driver |
| RJ45 + Magnetics | SI-52003-F (Bel Fuse) | Integrated magnetics, 10/100, PoE |
| PoE PD Controller | TBD | IEEE 802.3af, Class 3 |
| Buck Converter | TBD | 48V → 3.3V, separate IC |

## Power Architecture

```
RJ45 (PoE 48V) → PD Controller → Buck Converter → 3.3V rail → ESP32 + PHY
```

- PoE standard: **IEEE 802.3af**
- Power class: **Class 3** (up to 12.95W at PD)
- Estimated consumption: ~2W worst case
- RMII reference clock: 50 MHz from ESP32 GPIO17 → LAN8720A (no PHY crystal needed)

## Repository Structure

```
hardware/
  cosmo-mobilus-poe-matter-adapter/   # KiCad project
  datasheets/                         # Component datasheets
README.md
```

## Status

- [ ] Component selection
- [ ] Schematic
- [ ] PCB layout
- [ ] BOM
- [ ] Prototype
