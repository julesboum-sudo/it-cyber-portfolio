<div align="center">

# Réseaux Informatiques — Environnement & Labs

**Documentation technique, topologies d'émulation et mise en place reproductible des maquettes réseau.**

[![Émulation](https://img.shields.io/badge/Plateforme-EVE--NG-00A86B?style=for-the-badge)](#environnement-de-travail)
[![Images IOL](https://img.shields.io/badge/Cisco%20IOL-x86__64__crb__linux-1BA0D7?style=for-the-badge)](#images-cisco-iol--licences)
[![QEMU](https://img.shields.io/badge/QEMU-Pare--feu%20%26%20OS-0f2027?style=for-the-badge)](#bibliothèque-qemu-référencée)

</div>

---

## 🖥️ Environnement de travail

Les labs de cette section sont conçus et validés sous **EVE-NG**, en combinant :
- **Nœuds Cisco IOL/IOU** pour le routage et la commutation haute densité (campus, BGP, VRF, MPLS).
- **Machines virtuelles QEMU** pour les pare-feu, équipements réseau alternatifs, sondes et systèmes cibles.

### Organisation actuelle du dossier

```text
reseaux-informatiques/
├── 01-architectures-campus/
├── 02-routage-bgp-et-vrf/
└── 03-backbone-mpls-l3vpn/
