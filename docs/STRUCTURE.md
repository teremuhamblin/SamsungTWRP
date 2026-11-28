<div align="center">
# 🏗️ STRUCTURE
* — SamsungTWRP

Documentation de l'organisation du device tree · Galaxy A7 (2018) · SM-A750F
← Retour au README
</div>
🧭 Sommaire
Vue d'ensemble
Arborescence
Rôle des fichiers
Chaîne d'inclusion
Où modifier quoi
Conventions
Historique
🔍 Vue d'ensemble
Ce dépôt est un device tree TWRP destiné à être cloné dans device/samsung/a7y18lte d'une arborescence de sources TWRP (voir le README).
🌳 Arborescence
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
📋 Rôle des fichiers
🔗 Chaîne d'inclusion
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
🎯 Où modifier quoi
📐 Conventions
Commits au format type: description claire (ex. fix:, feat:, docs:).
Une branche par correction : fix/ma-correction.
Les en-têtes de fichiers portent SPDX-License-Identifier: Apache-2.0.
Tout bug est accompagné de adb pull /tmp/recovery.log.
🕓 Historique
<div align="center">
Distribué sous licence Apache 2.0 · Fait avec ❤️ pour la communauté Android
</div>
