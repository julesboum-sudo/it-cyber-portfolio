<div align="center">

# Lab 04 — Architecture Entreprise Multi-Couches & Interconnexion BGP

**Une maquette réseau 5 couches taillée pour la résilience : eBGP / iBGP, OSPF ECMP, LACP L3, VRRP Actif/Actif, DHCP & Durcissement d'Accès.**

[![Statut](https://img.shields.io/badge/Statut-Valid%C3%A9%20de%20bout%20en%20bout-00A86B?style=for-the-badge)](#validation-terrain)
[![Routage](https://img.shields.io/badge/BGP-AS%2065400%20%E2%86%94%20AS%2010000-1BA0D7?style=for-the-badge)](#cartographie-du-lab)
[![Plateforme](https://img.shields.io/badge/Lab-GNS3%20%2F%20Cisco%20IOS-0f2027?style=for-the-badge)](#contenu-du-dossier)

</div>

---

> **La promesse du lab :** montrer comment un réseau d'entreprise gère son propre Système Autonome (**AS 65400**) face à un domaine opérateur (**AS 10000**), tout en maintenant une haute disponibilité interne, une traduction d'adresses maîtrisée et un verrouillage strict de la couche d'accès.

![Topologie du lab BGP](./topologie.png)

## Architecture & plan de vol

Une topologie **12 équipements actifs** (4 routeurs, 8 commutateurs) + terminaux `VPCS`, pensée pour éliminer les points de défaillance uniques sur chaque plan :

| Couche | Équipements | Rôle stratégique |
| :--- | :--- | :--- |
| **Opérateur (AS 10000)** | `FAI-1`, `FAI-2` | Double transit externe, iBGP inter-FAI, sessions eBGP et diffusion de la route par défaut |
| **Bordure / Edge (AS 65400)** | `EDGE1`, `EDGE2` | Frontière BGP ↔ OSPF, redondance inter-Edge, traduction **PAT (`overload`)** vers l'extérieur |
| **Cœur L3** | `CORE1`, `CORE2` | Maillage en « X », commutation **OSPF area 0** en ECMP, agrégation **LACP L3 (`Port-channel20`)** |
| **Distribution** | `DS1`, `DS2` | Frontière L2/L3, **VRRP actif/actif** (`.254`), pools **DHCP** locaux, serveur **VTP v2**, **MST** (`TPE4_BGP`) |
| **Accès** | `ACAD1` – `ACAD4` | Segmentation dédiée (**HN**, **CIN**, **ICD**, **MSI**), trunks 802.1Q, sécurité de ports |

## Cartographie du lab

### 1. Cartographie logique & plans de contrôle

```text
                        [ AS 10000 — Opérateur ]
                   FAI-1 (Lo0: 1.1.1.101) ◄══iBGP══► FAI-2 (Lo0: 1.1.1.102)
                     │                                        │
                 eBGP│ (193.0.2.0/24)                 eBGP│ (192.0.3.0/24)
                     ▼                                        ▼
                        [ AS 65400 — Entreprise ]
                  EDGE1 (Lo0: 1.1.1.1)  ◄══iBGP══►  EDGE2 (Lo0: 1.1.1.2)
                     │  \  PAT (overload)   /  │
                     │   \   OSPF Area 0   /   │
                     ▼    ▼               ▼    ▼
                  CORE1 (1.1.1.11) ◄═Po20 LACP═► CORE2 (1.1.1.12)
                     │    \               /    │
                     ▼     ▼             ▼     ▼
                  DS1 (1.1.1.21)   ◄══Trunk══►  DS2 (1.1.1.22)
               [VRRP Master 100/120]       [VRRP Master 130/140]
                  │  │  │  │                  │  │  │  │
                  ▼  ▼  ▼  ▼                  ▼  ▼  ▼  ▼
               ACAD1  ACAD2                 ACAD3  ACAD4
              (V100) (V120)                (V130) (V140)
