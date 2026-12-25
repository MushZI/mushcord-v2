<div align="center">

![Mushcord v2](assets/banner.jpg)

# Mushcord v2

**Mod client natif haute performance pour Discord Phoenix — pensé pour l'audio studio 510 kbps Filterless.**

[![Release](https://img.shields.io/github/v/release/MushZI/mushcord-v2?style=for-the-badge&color=5865F2&label=Download%20Launcher)](https://github.com/MushZI/mushcord-v2/releases)
[![Audio](https://img.shields.io/badge/Audio-510%20kbps%20Stereo%20Filterless-22C55E?style=for-the-badge)](#audio-studio--filterless--stereo-510-kbps)
[![Platform](https://img.shields.io/badge/Platform-Windows%20(Phoenix)-8B5CF6?style=for-the-badge&logo=windows&logoColor=white)](#installation)

</div>

---

## Audio Studio — Filterless & Stereo 510 kbps

Le cœur de **Mushcord v2** est son moteur audio natif conçu pour délivrer la qualité micro la plus pure et la plus fidèle possible sur Discord Phoenix, sans aucun compromis :

![Mushcord v2 — Filterless Audio](assets/audio-filterless.jpg)

| Paramètre | Discord Standard | **Mushcord v2** |
| --- | --- | --- |
| **Canaux** | Mono (downmix forcé) | **Vrai Stéréo (2 canaux)** |
| **Bitrate max** | Bridé à 64 kbps | **Jusqu'à 510 kbps** |
| **Fréquence & Codec** | 24 kHz / mode voix | **48 kHz Fullband CELT** |
| **Filtre WebRTC (Low-Cut)** | Coupe les sub-basses (< 150 Hz) | **Mode Filterless (20 Hz – 20 kHz, courbe plate)** |
| **Complexité Opus** | Standard | **Réglable jusqu'à 10 (0 % packet loss, FEC OFF)** |
| **Partage d'écran** | Mono / compressé | **Stereo Screenshare haute fidélité** |
| **Multi-Instances** | Non supporté | **Stéréo & réglages synchronisés en direct sur toutes les instances** |

- **Vrai mode Filterless sans bug de pitch** : bypass complet du filtre passe-haut et du traitement WebRTC APM tout en gardant un pipeline 48 kHz / 2 canaux parfaitement stable.
- **Contrôle total en direct** : ajuste bitrate, complexité Opus, gain et options stéréo directement depuis l'interface Discord, appliqués instantanément sur l'instance principale et toutes tes instances secondaires.

---

## Fonctionnalités clés

![Mushcord v2 — Token Login, Multi-Instance & Fake Deafen](assets/features-showcase.jpg)

- **Token Login** : connexion instantanée par token et gestion multi-comptes ultra-rapide via le *Token Importer* et l'*Account Switcher* intégrés.
- **Multi-Instance** : lance plusieurs instances Discord simultanément avec synchronisation en temps réel de tes paramètres et de ton audio stéréo.
- **Fake Deafen / Fake Voice** : active *Fake Deafen* ou *Fake Mute* en un clic directement en salon vocal.
- **Et plein d'autres plugins intégrés** : confidentialité, interface, logs, personnalisation, outils vocaux et plus de 250 modules prêts à l'emploi directement dans les paramètres.

---

## Installation

1. Télécharge le **Mushcord v2 Launcher** depuis la page [**Releases**](https://github.com/MushZI/mushcord-v2/releases).
2. Lance le launcher et clique sur **Install** — détection de Discord Phoenix, installation et mises à jour automatiques.
3. Relance Discord et profite de **Mushcord v2**.

---

## Crédits & Licence

- **Crédits** : Basé sur le travail remarquable de l'équipe [**Equicord**](https://github.com/Equicord/Equicord-2) (architecture Discord Phoenix & base de plugins). Merci à tous leurs contributeurs.
- **Avertissement** : Discord est une marque déposée de Discord Inc. Mushcord v2 n'est ni affilié ni approuvé par Discord Inc.