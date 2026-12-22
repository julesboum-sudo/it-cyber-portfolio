# Lab 04 — Architecture réseau hiérarchique interconnectée en BGP (TPE 04)

Conception, déploiement et audit d'une topologie à 5 couches sous **GNS3 / Cisco IOS** reliant un domaine d'entreprise (**AS 65400**) à un domaine opérateur (**AS 10000**) avec redondance interne et externe.

![Topologie du lab BGP](./topologie.png)

## Périmètre technique
- **Bordure & routage externe :** eBGP et iBGP entre `FAI-1` / `FAI-2` (AS 10000) et `EDGE1` / `EDGE2` (AS 65400), diffusion de route par défaut, traduction **PAT (`overload`)**.
- **Routage interne & cœur :** **OSPF area 0**, agrégation **LACP** (`Port-channel20` L3 entre `CORE1` et `CORE2`).
- **Distribution & accès :** **VRRP** actif/actif (`172.17.100.254`, `172.17.120.254`, `172.17.130.254`, `172.17.140.254`), **DHCP**, **VTP v2** (`TPE4_ACADENSPY`), **MST** (`TPE4_BGP`) en distribution, **Rapid PVST+** et durcissement de ports (`port-security`, `bpduguard`, `portfast`) sur `ACAD1`–`ACAD4`.

## Validation nominale relevée
- Bail DHCP et connectivité ICMP depuis `VPC17` (VLAN 100, `172.17.100.4/24`) vers `172.17.4.5` : **5/5 paquets (0 % perte)**, latence moyenne **4,193 ms**, **TTL 251**.

## Écarts relevés lors de l'audit (et pistes de correction)
- Absence de `next-hop-self` sur les voisinages iBGP (empêchant la bascule automatique vers le chemin alternatif).
- `Port-channel20` (`172.17.0.16/30`) non déclaré dans `router ospf 1` sur `CORE1`/`CORE2`.
- Déclarations `network` BGP incohérentes sur `EDGE1`/`EDGE2` et `no shutdown` manquant sur `CORE2 e1/0`.
- Plages `ip dhcp excluded-address` sur `DS2` trop larges sur `CIN`/`ICD`/`MSI` dans le script final, et cohabitation **MST** / **Rapid PVST+** à la frontière distribution-accès.

## Documents joints
- Rapport complet : [`Rapport_TPE04_BGP_BOUM_LIKAK_JULES_DAROLD.pdf`](./Rapport_TPE04_BGP_BOUM_LIKAK_JULES_DAROLD.pdf)
- Schéma : [`topologie.jpg`](./topologie.png)
