<div align="center">

# PadForge

**Un seul logiciel pour toutes vos manettes. Toutes marques. Toutes générations.**

[![Statut](https://img.shields.io/badge/statut-b%C3%AAta%20priv%C3%A9e-orange)](#statut--diffusion-publique)
[![Plateforme](https://img.shields.io/badge/plateforme-Windows%2010%2F11%20x64-blue)](#)
[![Manettes](https://img.shields.io/badge/identifiants%20reconnus-219-brightgreen)](COMPATIBILITY.md)
[![Hors ligne](https://img.shields.io/badge/100%25%20local-sans%20compte-lightgrey)](#principes)

[English](README.md) · [Français](README.fr.md) · [Feuille de route](ROADMAP.md) · [Compatibilité](COMPATIBILITY.md) · [Bêta-testeurs](BETA_TESTERS.md)

</div>

---

**PadForge** *(développé initialement sous le nom de travail Atelier)* est un logiciel Windows universel de configuration de manettes et de docks de charge, conçu pour remplacer les utilitaires constructeurs fragmentés.

Que vous jouiez avec une manette pro récente à palettes arrière et dock 162 LED, ou avec une ancienne DualShock 4 touchée par la dérive des sticks, PadForge vise à offrir un outil rapide, local et transparent pour régler, diagnostiquer et prolonger la vie de votre matériel.

## Pourquoi PadForge ?

- **Universel et multi-générations** : 219 identifiants matériels reconnus sur 21 marques (Sony, Microsoft, Nintendo, Flydigi, 8BitDo, GameSir, Razer, GuliKit, Nacon, Logitech, SCUF…), avec une interface strictement adaptée aux capacités réelles de chaque modèle et de chaque connexion (USB, dongle 2,4 GHz, Bluetooth).
- **Transparence totale sur ce qui est appliqué** : PadForge distingue toujours un **aperçu simulé**, un **traitement en direct sur le PC** et un **réglage écrit dans la mémoire de l'appareil**. Rien n'est envoyé à votre matériel sans confirmation explicite.
- **Santé des sticks & Stand de visée intégrés** : diagnostiquez la dérive dans le temps, essayez une correction de zone morte ou de courbe dans un stand interactif, et lancez une **comparaison A/B à l'aveugle** pour juger au toucher avant d'appliquer.
- **Profils universels inter-marques** *(en cours)* : partage de profils avec filtrage automatique des réglages incompatibles et migration de vos réglages d'un fabricant à l'autre.
- **Mode Restauration** *(prévu)* : parcours dédiés pour compenser la dérive des sticks, les gâchettes fatiguées et les boutons défectueux des anciennes manettes.

## Principes

- **Gratuit** — sans abonnement, sans fonctions de base verrouillées.
- **Sans publicité, sans télémétrie, sans compte obligatoire** — fonctionne 100 % en local et hors ligne.
- **Sûr par défaut** — les manettes inconnues ou ambiguës restent en mode sûr ; aucune trame propriétaire risquée n'est envoyée sans vérification.

## Aperçus

> *Toutes les captures ci-dessous proviennent de sessions simulées utilisant uniquement des visuels redistribuables (aucune photo officielle constructeur).*

| Santé des sticks et dérive | Stand de visée interactif |
| :---: | :---: |
| ![Santé des sticks](assets/sante.png) | ![Stand de visée](assets/stand.png) |

| Comparaison A/B à l'aveugle | Suivi de mes jeux |
| :---: | :---: |
| ![Comparaison A/B](assets/comparaison.png) | ![Suivi de mes jeux](assets/suivi.png) |

| Guide de la manette (dessin vectoriel) |
| :---: |
| ![Guide de la manette](assets/sans-photo.png) |

## Statut & diffusion publique

PadForge est actuellement en **bêta privée (0.2.0-beta.34)** avec **1 236 tests automatisés** qui passent en local et sur GitHub Actions (Windows).

- **Téléchargement public pas encore ouvert** : les tests automatisés ne remplacent pas la validation physique sur vraies manettes (USB, Bluetooth, dongles et en jeu).
- **Code source** : le dépôt principal reste privé pour le moment, le temps de terminer la validation matérielle et de définir la stratégie de licence. Ce dépôt public sert de **vitrine, base de compatibilité, feuille de route et suivi communautaire**.

## Participer

Nous recherchons des retours et des bêta-testeurs — en particulier sur les **anciennes manettes** (DualShock 4, DualShock 3, Xbox 360, Xbox One, Switch Pro, Joy-Con) et les **marques tierces** (8BitDo, GameSir, Razer, GuliKit, Flydigi, Nacon).

- **Signaler un bug** → [Ouvrir un rapport de bug](../../issues/new?template=bug_report.yml)
- **Demander une manette** → [Demander une compatibilité matérielle](../../issues/new?template=controller_request.yml)
- **Rejoindre la bêta** → [Candidater comme bêta-testeur](../../issues/new?template=beta_tester.yml) (voir [BETA_TESTERS.md](BETA_TESTERS.md))
