<div align="center">

# PadForge

**One app for every controller. Every brand. Every generation.**

[![Status](https://img.shields.io/badge/status-private%20beta-orange)](#status--public-release)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-blue)](#)
[![Controllers](https://img.shields.io/badge/recognized%20IDs-219-brightgreen)](COMPATIBILITY.md)
[![Offline](https://img.shields.io/badge/local--first-no%20account%20required-lightgrey)](#principles)

[English](README.md) · [Français](README.fr.md) · [Roadmap](ROADMAP.md) · [Compatibility](COMPATIBILITY.md) · [Beta Testers](BETA_TESTERS.md)

</div>

---

**PadForge** *(formerly developed under the codename Atelier)* is a universal Windows controller and charging dock configurator built to replace fragmented manufacturer utilities.

Whether you play on a brand-new pro controller with back paddles and a 162-LED dock, or an aging DualShock 4 with stick drift, PadForge aims to give you one fast, local, and transparent tool to tune, diagnose, and extend the life of your hardware.

## Why PadForge?

- **Universal & multi-generation**: 219 hardware IDs recognized across 21 brands (Sony, Microsoft, Nintendo, Flydigi, 8BitDo, GameSir, Razer, GuliKit, Nacon, Logitech, SCUF, and more), with strict capability adaptation per model and connection type (USB, 2.4 GHz dongle, Bluetooth).
- **Clear separation of effects**: PadForge always distinguishes between a **simulated preview**, a **live PC engine adjustment**, and a **setting written to device memory**. Nothing is sent to your hardware without explicit confirmation.
- **Built-in Stick Health & Aim Range**: Diagnose stick drift over time, test deadzone or curve tweaks in an interactive aim range, and run **blind A/B comparisons** to feel the difference before committing.
- **Cross-brand profile portability** *(in progress)*: Share profiles with automatic compatibility filtering and migrate your favorite game setups when switching from one manufacturer to another.
- **Controller Restoration** *(planned)*: Dedicated workflows to compensate stick drift, worn triggers, and failing buttons on older controllers.

## Principles

- **Free** — no subscription, no paywalled basic features.
- **No ads, no telemetry, no account required** — runs 100% locally and offline.
- **Safe by default** — unknown or ambiguous controllers stay in safe mode; no risky proprietary packets are ever sent unverified.

## Previews

> *All screenshots below were captured from simulated sessions using redistributable vector/UI assets (no manufacturer product photos).*

| Stick Health & Drift Check | Interactive Aim Range |
| :---: | :---: |
| ![Stick Health](assets/sante.png) | ![Aim Range](assets/stand.png) |

| Blind A/B Setting Comparison | Game Session Tracking |
| :---: | :---: |
| ![A/B Comparison](assets/comparaison.png) | ![Game Tracking](assets/suivi.png) |

| Controller Guide (Vector Fallback) |
| :---: |
| ![Controller Guide](assets/sans-photo.png) |

## Status & Public Release

PadForge is currently in **private beta (0.2.0-beta.34)** with **1,236 automated tests** passing locally and on GitHub Actions Windows runners.

- **Public downloads are not open yet**: automated tests do not replace real hardware validation across USB, Bluetooth, dongles, and live games.
- **Source code**: the core application repository remains private for now while we finalize hardware validation and choose the long-term licensing model. This public repository serves as our **showcase, compatibility hub, roadmap, and community tracker**.

## Get Involved

We are actively looking for community feedback and hardware testers — especially for **older controllers** (DualShock 4, DualShock 3, Xbox 360, Xbox One, Switch Pro, Joy-Con) and **third-party brands** (8BitDo, GameSir, Razer, GuliKit, Flydigi, Nacon).

- **Report a bug** → [Open a Bug Report](../../issues/new?template=bug_report.yml)
- **Request a controller** → [Request Controller Compatibility](../../issues/new?template=controller_request.yml)
- **Join the beta** → [Apply as a Beta Tester](../../issues/new?template=beta_tester.yml) (see [BETA_TESTERS.md](BETA_TESTERS.md))
