# PadForge Hardware Compatibility

> **Important:** PadForge is currently in private beta. "Software implemented" means the detection, test bench, or protocol support exists and passes automated tests on synthetic data. **Physical validation on real controllers is still ongoing.**

## Overview by Manufacturer

| Manufacturer | Models | Software Status |
| :--- | :--- | :--- |
| **Sony** | DualSense, DualSense Edge | 🟢 Advanced (USB profile read/write on Edge, sensors) |
| **Sony** | DualShock 4 (V1 & V2) | 🟡 Integrated, expanding |
| **Sony** | DualShock 3, Sixaxis | 🔴 Planned |
| **Microsoft** | Xbox Series X\|S, Elite Series 2, One S | 🟢 Advanced (trigger rumble on supported USB IDs) |
| **Microsoft** | Xbox One (original), Elite 1 | 🟡 Expanding |
| **Microsoft** | Xbox 360 (wired & wireless) | 🟠 Basic |
| **Nintendo** | Switch Pro, Switch 2 Pro | 🟡 Partial (digital ZL/ZR, raw stick readback) |
| **Nintendo** | Joy-Con, Wii U Pro, GameCube | 🔴 Planned |
| **Flydigi** | Vader 5 Pro, Apex 5, Direwolf, Charging Dock 2 Pro | 🟡 Advanced on Vader 5 Pro (<7.2) & Dock 2 Pro; expanding |
| **8BitDo** | Ultimate 2 Wireless, Pro 2, SN30 Pro | 🟡 Partial (USB XInput profile readback on Ultimate 2) |
| **GameSir** | G7 Pro, Cyclone 2, Nova 2, Tarantula Pro | 🟡 Partial (device info & test bench) |
| **Razer** | Wolverine, Raiju | 🟡 Partial (test bench) |
| **Others** | GuliKit, Nacon, PowerA, HORI, PDP, Logitech, ASUS, Corsair, SCUF, Turtle Beach, Valve | 🟠 Recognition & generic support, expanding |
| **Generic** | XInput, DirectInput, standard HID | 🟡 Base support in safe mode |

## Recognized Hardware IDs (219 total)

PadForge currently recognizes **219 USB/Bluetooth hardware IDs** across 21 brands (controllers, docks, and receivers). Recognizing an ID gives the device a clear name and safe-mode profile; it never sends unverified proprietary commands.

- **8BitDo** (38) · **GameSir** (55) · **Razer** (29) · **Microsoft** (23) · **Nintendo** (13) · **Nacon** (10) · **Sony** (8) · **ASUS** (8) · **Flydigi** (7) · **Logitech** (6) · **HORI** (4) · **PowerA** (4) · **Turtle Beach** (3) · **BEITONG** (2) · **Corsair** (2) · **PDP** (2) · **GuliKit** (1) · **LeadJoy** (1) · **Machenike** (1) · **SCUF** (1) · **Valve** (1).

## Request a Controller

Don't see your controller or connection mode? Open a [Controller Compatibility Request](../../issues/new?template=controller_request.yml) with your model name, connection type (USB / Bluetooth / dongle), and VID:PID if known.
