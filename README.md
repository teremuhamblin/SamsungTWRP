# 📱 SamsungTWRP
· Galaxy A7 (2018)

---

<div align="center">

SM-A750F · a7y18lte · Exynos 7885
Device tree TWRP moderne, propre et prêt pour la production 🚀

---

✨ Aperçu · 📦 Specs · 🛠️ Build · ⚡ Flash · 🤝 Contribuer
</div>

## ✨ Aperçu
```text
- Ce dépôt contient l'arbre de configuration (device tree).
- Permettant de compiler TWRP pour le Samsung Galaxy A7 (2018).
```
- 🔧 Configuration optimisée pour arm64
- 🔐 Prise en charge du chiffrement /data (selon firmware)
- 💾 Support MTP, ADB, sideload, OTG
- 🌙 Interface TWRP fluide et personnalisable
- 🧩 Basé sur le générateur de SebaUbuntu

[!WARNING]
* *Flasher une recovery custom peut annuler la garantie, déclencher Knox (irréversible) et risque de rendre l'appareil inutilisable.
   * Sauvegardez vos données.
   * Vous agissez sous votre responsabilité.
   * 📦 Spécifications
   * ✅ Fonctionnalités

* ** Légende : ✅ OK · ❌ KO
* ** ❓ non testé** (*à mettre à jour après vos tests*)
   * 🛠️ Compilation
   * 📋 Prérequis
   * 🐧 Linux 64 bits (Ubuntu 20.04+)
   * 🧠 16 Go RAM minimum · 💽 150 Go libres
   * 📦 git repo python3 build-essential bc bison flex libssl-dev zip curl

# 🚧 Étapes
## 1️⃣ Sources TWRP minimales
```text
mkdir ~/twrp && cd ~/twrp
repo init --depth=1 -u https://github.com/minimal-manifest-twrp/platform_manifest_twrp_aosp.git -b twrp-12.1
repo sync -j$(nproc) --force-sync
```

## 2️⃣ Device tree
```text
git clone https://github.com/<votre-compte>/SamsungTWRP.git device/samsung/a7y18lte
```

## 3️⃣ Build
```export ALLOW_MISSING_DEPENDENCIES=true
source build/envsetup.sh
lunch twrp_a7y18lte-eng
mka recoveryimage
```

## 📁 Résultat :
**out/target/product/a7y18lte/recovery.img**
## [!TIP]
- Sans partition recovery dédiée, utilisez mka bootimage.

# ⚡ Installation
<details>
<summary><b>🪟 Via Odin (Windows)</b></summary>

### 🔓 Activez Déverrouillage OEM puis déverrouillez le bootloader
### 📲 Mode Download : Volume Haut + Volume Bas, puis branchez l'USB
### 📦 Chargez recovery.img (.tar) dans AP
### 🚫 Décochez Auto Reboot, flashez
### 🔁 Redémarrez directement en recovery
</details>
<details>
<summary><b>🐧 Via Heimdall (Linux / macOS)</b></summary>
heimdall flash --RECOVERY recovery.img --no-reboot
</details>
[!IMPORTANT]
Pour éviter l'écrasement de la recovery, flashez un vbmeta désactivé et/ou un multidisabler.

### 🗂️ Structure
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

# 🐞 Problèmes connus
## 🔐 Déchiffrement potentiellement incomplet selon le firmware
* 📱 Comportement variable selon la variante (A750F, A750FN, A750G…)
* 🧾 Joignez un log pour tout bug : adb pull /tmp/recovery.log

## 🤝 Contribuer
- 🍴 Forkez le dépôt
- 🌿 git checkout -b fix/ma-correction
- 💬 git commit -m "fix: description claire"
- 📤 git push puis ouvrez une Pull Request

##🙏 Crédits
🧡 TeamWin / TWRP
🛠️ SebaUbuntu · twrpdtgen
🌍 Communauté AOSP & XDA

## 📄 Licence
> Distribué sous licence Apache 2.0.

---

# Copyright (C) 2023
- The Android Open Source Project
- TWRP device tree generator

# SPDX-License-Identifier: Apache-2.0

<div align="center">
⭐ Un petit star si ce projet vous aide ! ⭐
Fait avec ❤️ et ☕ pour la communauté Android
</div>

<!--
Les spécifications et statuts viennent de mes connaissances générales, sans recherche en ligne. Vérifiez-les avant publication.
-->
