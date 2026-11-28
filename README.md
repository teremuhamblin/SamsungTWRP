<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=200&section=header&text=SamsungTWRP&fontSize=62&fontColor=ffffff&animation=fadeIn&desc=Galaxy%20A7%20(2018)%20·%20SM-A750F%20·%20a7y18lte&descSize=18&descAlignY=72" alt="SamsungTWRP banner"/>

**Device tree TWRP moderne, propre et prêt pour la production** 🚀

![Device](https://img.shields.io/badge/Device-Galaxy%20A7%202018-EF4444?style=for-the-badge&logo=samsung&logoColor=white)
![SoC](https://img.shields.io/badge/SoC-Exynos%207885-EF4444?style=for-the-badge)
![Arch](https://img.shields.io/badge/Arch-arm64-EF4444?style=for-the-badge)
![TWRP](https://img.shields.io/badge/TWRP-12.1-EF4444?style=for-the-badge)
![License](https://img.shields.io/badge/License-Apache%202.0-EF4444?style=for-the-badge)

---

![Stars](https://img.shields.io/github/stars/<votre-compte>/SamsungTWRP?style=flat-square&color=facc15)
![Forks](https://img.shields.io/github/forks/<votre-compte>/SamsungTWRP?style=flat-square&color=38bdf8)
![Issues](https://img.shields.io/github/issues/<votre-compte>/SamsungTWRP?style=flat-square&color=fb7185)
![Last commit](https://img.shields.io/github/last-commit/<votre-compte>/SamsungTWRP?style=flat-square&color=a78bfa)

---

[✨ Aperçu](#-aperçu) · [🧭 Sommaire](#-sommaire) · [🛠️ Build](#️-compilation) · [⚡ Flash](#-installation) · [🐞 Bugs](#-problèmes-connus) · [🤝 Contribuer](#-contribuer)

</div>

---

## 🧭 Sommaire

| Je veux… | Aller à |
|---|---|
| 🔍 Comprendre le projet | [Aperçu](#-aperçu) · [Architecture](#-architecture) |
| ⚡ Installer la recovery | [Installation](#-installation) |
| 🛠️ Compiler moi-même | [Compilation](#️-compilation) |
| 🧪 Vérifier ce qui marche | [Fonctionnalités](#-fonctionnalités) |
| 🐞 Signaler un bug | [Problèmes connus](#-problèmes-connus) |
| 🤝 Participer | [Contribuer](#-contribuer) |
| 📄 Infos légales | [Crédits](#-crédits) · [Licence](#-licence) |

---

## ✨ Aperçu

Ce dépôt contient l'**arbre de configuration (device tree)** permettant de compiler **TWRP** pour le **Samsung Galaxy A7 (2018)**.

| | |
|---|---|
| 🔧 **Architecture** | Configuration optimisée pour arm64 |
| 🔐 **Chiffrement** | Prise en charge de `/data` (selon firmware) |
| 💾 **Connectivité** | MTP, ADB, sideload, OTG |
| 🌙 **Interface** | TWRP fluide et personnalisable |
| 🧩 **Base** | Généré avec [twrpdtgen](https://github.com/twrpdtgen/android_device_tree_generator) de SebaUbuntu |

> [!WARNING]
> Flasher une recovery custom peut **annuler la garantie**, **déclencher Knox (irréversible)** et rendre l'appareil inutilisable.
> - 💾 Sauvegardez vos données.
> - ⚖️ Vous agissez sous votre entière responsabilité.

---

## 🏗️ Architecture

### Pipeline de build

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#7C3AED','primaryTextColor':'#fff','lineColor':'#06B6D4','secondaryColor':'#0f172a','tertiaryColor':'#1e293b'}}}%%
flowchart LR
    A([📥 repo init / sync]):::s --> B[📂 Clone device tree]:::s
    B --> C[⚙️ lunch twrp_a7y18lte-eng]:::b
    C --> D[🔨 mka recoveryimage]:::b
    D --> E{{💿 recovery.img}}:::o
    E --> F[📦 Odin .tar / Heimdall]:::f
    F --> G([🚀 Boot TWRP]):::o

    classDef s fill:#0ea5e9,stroke:#0369a1,color:#fff
    classDef b fill:#7C3AED,stroke:#5b21b6,color:#fff
    classDef o fill:#10b981,stroke:#047857,color:#fff
    classDef f fill:#f59e0b,stroke:#b45309,color:#fff
```

### Séquence de flash

```mermaid
sequenceDiagram
    autonumber
    actor U as 👤 Utilisateur
    participant P as 📱 Galaxy A7
    participant T as 🖥️ Odin / Heimdall
    U->>P: Activer Déverrouillage OEM
    U->>P: Mode Download (Vol+ + Vol-)
    P-->>T: Connexion USB
    U->>T: Charger recovery.img (AP)
    T->>P: Flash (Auto Reboot désactivé)
    U->>P: Redémarrage direct en recovery
    P-->>U: ✅ TWRP démarre
```

### Structure du dépôt

```mermaid
mindmap
  root((📦 SamsungTWRP))
    ⚙️ Build
      Android.mk
      AndroidProducts.mk
      BoardConfig.mk
      device.mk
      twrp_a7y18lte.mk
    📂 prebuilt
      Kernel
      DTB
      DTBO
    📂 recovery/root
      Init
      Ressources
    📜 README.md
```

<details>
<summary>🌳 Vue arborescente</summary>

```text
📦 SamsungTWRP
 ┣ 📜 Android.mk
 ┣ 📜 AndroidProducts.mk
 ┣ 📜 BoardConfig.mk
 ┣ 📜 device.mk
 ┣ 📜 twrp_a7y18lte.mk
 ┣ 📂 prebuilt/        → Kernel, DTB, DTBO
 ┣ 📂 recovery/root/   → Init & ressources
 ┗ 📜 README.md
```
</details>

---

## 📦 Spécifications

| Élément | Valeur |
|---|---|
| 📱 Appareil | Samsung Galaxy A7 (2018) |
| 🏷️ Modèle | SM-A750F |
| 🧬 Codename | `a7y18lte` |
| 🧠 SoC | Exynos 7885 |
| 🏗️ Architecture | arm64 |
| 🌿 Branche TWRP | twrp-12.1 |

> [!NOTE]
> Ces spécifications proviennent de connaissances générales, sans vérification en ligne. Vérifiez-les avant publication.

## ✅ Fonctionnalités

Légende : ✅ OK · ❌ KO · ❓ non testé

| Fonction | Statut |
|---|:---:|
| Boot recovery | ❓ |
| Affichage / tactile | ❓ |
| ADB / Sideload | ❓ |
| MTP | ❓ |
| OTG | ❓ |
| Déchiffrement `/data` | ❓ |
| Stockage SD | ❓ |
| Backup / Restore | ❓ |

```mermaid
pie showData title Couverture des tests (à mettre à jour)
    "✅ OK" : 0
    "❌ KO" : 0
    "❓ Non testé" : 8
```

---

## 🛠️ Compilation

### 📋 Prérequis

- 🐧 Linux 64 bits (Ubuntu 20.04+)
- 🧠 16 Go de RAM minimum · 💽 150 Go libres
- 📦 Paquets : `git repo python3 build-essential bc bison flex libssl-dev zip curl`

### 🚧 Étapes

**1️⃣ Sources TWRP minimales**

```bash
mkdir ~/twrp && cd ~/twrp
repo init --depth=1 -u [https://github.com/minimal-manifest-twrp/platform_manifest_twrp_aosp.git](https://github.com/minimal-manifest-twrp/platform_manifest_twrp_aosp.git) -b twrp-12.1
repo sync -j$(nproc) --force-sync
```

**2️⃣ Device tree**

```bash
git clone [https://github.com/](https://github.com/)<votre-compte>/SamsungTWRP.git device/samsung/a7y18lte
```

**3️⃣ Build**

```bash
export ALLOW_MISSING_DEPENDENCIES=true
source build/envsetup.sh
lunch twrp_a7y18lte-eng
mka recoveryimage
```

📁 **Résultat :** `out/target/product/a7y18lte/recovery.img`

> [!TIP]
> Sans partition recovery dédiée, utilisez `mka bootimage`.

---

## ⚡ Installation

<details open>
<summary><b>🪟 Via Odin (Windows)</b></summary>

1. 🔓 Activez **Déverrouillage OEM**, puis déverrouillez le bootloader.
2. 📲 Passez en mode Download : Volume Haut + Volume Bas, puis branchez l'USB.
3. 📦 Chargez `recovery.img` (`.tar`) dans **AP**.
4. 🚫 Décochez **Auto Reboot**, puis flashez.
5. 🔁 Redémarrez directement en recovery.

</details>

<details>
<summary><b>🐧 Via Heimdall (Linux / macOS)</b></summary>

```bash
heimdall flash --RECOVERY recovery.img --no-reboot
```

</details>

> [!IMPORTANT]
> Pour éviter l'écrasement de la recovery, flashez un **vbmeta désactivé** et/ou un **multidisabler**.

---

## 🐞 Problèmes connus

### 🔐 Déchiffrement potentiellement incomplet selon le firmware

- 📱 Comportement variable selon la variante (A750F, A750FN, A750G…).
- 🧾 Joignez un log pour tout bug :

```bash
adb pull /tmp/recovery.log
```

---

## 🤝 Contribuer

```mermaid
gitGraph
    commit id: "main"
    branch fix/ma-correction
    checkout fix/ma-correction
    commit id: "fix: description claire"
    checkout main
    merge fix/ma-correction id: "Pull Request ✅"
```

1. 🍴 Forkez le dépôt.
2. 🌿 `git checkout -b fix/ma-correction`
3. 💬 `git commit -m "fix: description claire"`
4. 📤 `git push`, puis ouvrez une **Pull Request**.

---

## 🙏 Crédits

- 🧡 **TeamWin / TWRP**
- 🛠️ **SebaUbuntu** · twrpdtgen
- 🌍 Communauté **AOSP** & **XDA**

## 📄 Licence

Distribué sous licence **Apache 2.0**.

```text
Copyright (C) 2023
The Android Open Source Project
TWRP device tree generator

SPDX-License-Identifier: Apache-2.0
```

---

<div align="center">

⭐ **Un petit star si ce projet vous aide !** ⭐

Fait avec ❤️ et ☕ pour la communauté Android

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=100&section=footer" alt="footer"/>

</div>
