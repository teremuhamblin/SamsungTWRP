<div align="center">

# 🏗️ STRUCTURE — SamsungTWRP

![Version](https://img.shields.io/badge/version-1.0-7C3AED?style=for-the-badge)
![Device](https://img.shields.io/badge/device-a7y18lte-06B6D4?style=for-the-badge)
![License](https://img.shields.io/badge/license-Apache%202.0-EF4444?style=for-the-badge)

**Documentation de l'organisation du device tree · Galaxy A7 (2018) · SM-A750F**

[← Retour au README](../README.md)

</div>

---

## 🧭 Sommaire

1. [Vue d'ensemble](#-vue-densemble)
2. [Arborescence](#-arborescence)
3. [Rôle des fichiers](#-rôle-des-fichiers)
4. [Chaîne d'inclusion](#-chaîne-dinclusion)
5. [Où modifier quoi](#-où-modifier-quoi)
6. [Conventions](#-conventions)
7. [Historique](#-historique)

---

## 🔍 Vue d'ensemble

Ce dépôt est un **device tree TWRP** destiné à être cloné dans `device/samsung/a7y18lte` d'une arborescence de sources TWRP (voir le [README](../README.md#️-compilation)).

| Élément | Valeur |
|---|---|
| Appareil | Samsung Galaxy A7 (2018) |
| Modèle | SM-A750F |
| Codename | `a7y18lte` |
| SoC | Exynos 7885 |
| Cible de build | `twrp_a7y18lte-eng` |

---

## 🌳 Arborescence

```text
📦 SamsungTWRP
 ┣ 📜 Android.mk
 ┣ 📜 AndroidProducts.mk
 ┣ 📜 BoardConfig.mk
 ┣ 📜 device.mk
 ┣ 📜 twrp_a7y18lte.mk
 ┣ 📂 prebuilt/        → Kernel, DTB, DTBO
 ┣ 📂 recovery/root/   → Init & ressources
 ┣ 📂 docs/
 ┃ ┗ 📜 STRUCTURE.md
 ┣ 📜 LICENSE
 ┗ 📜 README.md
```

---

## 📋 Rôle des fichiers

| Fichier / dossier | Rôle |
|---|---|
| `Android.mk` | Point d'entrée du module pour le système de build. |
| `AndroidProducts.mk` | Déclare les produits et combos `lunch` disponibles. |
| `twrp_a7y18lte.mk` | Définition du produit TWRP (nom, marque, modèle, héritages). |
| `device.mk` | Paquets et propriétés communes de l'appareil. |
| `BoardConfig.mk` | Configuration matérielle : architecture, partitions, kernel, chiffrement, options TWRP. |
| `prebuilt/` | Binaires préconstruits : kernel, DTB, DTBO. |
| `recovery/root/` | Fichiers copiés dans le ramdisk de la recovery : scripts init, fstab, ressources. |
| `docs/` | Documentation du projet. |
| `LICENSE` | Texte de la licence Apache 2.0. |

---

## 🔗 Chaîne d'inclusion

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#7C3AED','primaryTextColor':'#fff','lineColor':'#06B6D4'}}}%%
flowchart TD
    L[/"lunch twrp_a7y18lte-eng"/] --> AP[AndroidProducts.mk]
    AP --> P[twrp_a7y18lte.mk]
    P --> D[device.mk]
    D --> R[recovery/root/]
    D --> PB[prebuilt/]
    L --> A[Android.mk]
    A --> BC[BoardConfig.mk]
    BC --> PB
    R --> IMG{{recovery.img}}
    PB --> IMG
```

---

## 🎯 Où modifier quoi

| Objectif | Fichier concerné |
|---|---|
| Changer le nom ou les propriétés du produit | `twrp_a7y18lte.mk` |
| Ajuster partitions, kernel ou flags TWRP | `BoardConfig.mk` |
| Ajouter un paquet ou une propriété | `device.mk` |
| Corriger le montage ou l'init en recovery | `recovery/root/` |
| Mettre à jour kernel, DTB ou DTBO | `prebuilt/` |
| Déclarer un nouveau combo `lunch` | `AndroidProducts.mk` |

---

## 📐 Conventions

- Commits au format `type: description claire` (ex. `fix:`, `feat:`, `docs:`).
- Une branche par correction : `fix/ma-correction`.
- Les en-têtes de fichiers portent `SPDX-License-Identifier: Apache-2.0`.
- Tout bug est accompagné de `adb pull /tmp/recovery.log`.

---

## 🕓 Historique

| Version | Date | Description |
|---|---|---|
| **1.0** | 2026-11-28 | Version initiale du document. |

---

<div align="center">

Distribué sous licence [Apache 2.0](../LICENSE) · Fait avec ❤️ pour la communauté Android

</div>
