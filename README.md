# Interconnexion de sites distants via tunnel GRE

> Simulation GNS3 d'un tunnel GRE entre deux sites (Bangui et Abidjan) avec segmentation VLAN, routage statique et validation bout en bout.

![GNS3](https://img.shields.io/badge/Lab-GNS3-0C7CD5?style=for-the-badge)
![Cisco IOS](https://img.shields.io/badge/Equipements-Cisco%20IOS-1D4ED8?style=for-the-badge)
![Tunnel GRE](https://img.shields.io/badge/Tunnel-GRE-7C3AED?style=for-the-badge)
![VLAN 802.1Q](https://img.shields.io/badge/Segmentation-VLAN%20802.1Q-0F766E?style=for-the-badge)
![Routage statique](https://img.shields.io/badge/Routage-Statique-B45309?style=for-the-badge)
![Wireshark](https://img.shields.io/badge/Validation-Wireshark-2563EB?style=for-the-badge)

## Sommaire

- [Vue d'ensemble](#vue-densemble)
- [Topologie](#topologie)
- [Architecture technique](#architecture-technique)
- [Plan d'adressage](#plan-dadressage)
- [Contenu du depot](#contenu-du-depot)
- [Validation et resultats](#validation-et-resultats)
- [Auteur](#auteur)

## Vue d'ensemble

Ce projet met en oeuvre un tunnel GRE entre deux routeurs de site, relies par un routeur ISP jouant le role de reseau public.  
L'objectif est d'assurer la communication inter-sites entre VLANs distants comme s'ils etaient sur une meme infrastructure etendue.

**Contexte portfolio:** ce livrable met en avant la conception reseau, la configuration des equipements et la validation technique du fonctionnement inter-sites.

### Objectifs pedagogiques

- Etablir un tunnel GRE fonctionnel sur WAN public.
- Segmenter chaque LAN en VLANs avec trunk 802.1Q.
- Router les reseaux distants via interfaces Tunnel.
- Verifier la connectivite avec ping, traceroute et captures Wireshark.

## Topologie

![Topologie GNS3](./2%20-%20Results/Topologie.png)

## Architecture technique

- **Site Bangui:** `R1`, `S1`, VLAN `11`, `22`, `33`
- **Site Abidjan:** `R2`, `S2`, VLAN `44`, `55`, `66`
- **Reseau de transit:** `ISP`
- **Tunnel GRE:** `R1 Tunnel0 (10.10.10.1/30) <-> R2 Tunnel0 (10.10.10.2/30)`
- **Routage:** routes statiques vers les reseaux distants via le tunnel

## Plan d'adressage

### WAN et tunnel

| Equipement | Interface | Adresse IP |
| :--- | :--- | :--- |
| R1 | `e0/0` | `41.78.120.2/24` |
| ISP | `e0/0` | `41.78.120.1/24` |
| R2 | `e0/0` | `41.189.96.2/24` |
| ISP | `e0/1` | `41.189.96.1/24` |
| R1 | `Tunnel0` | `10.10.10.1/30` |
| R2 | `Tunnel0` | `10.10.10.2/30` |

### VLANs et passerelles

| Site | VLAN | Reseau | Passerelle |
| :--- | :--- | :--- | :--- |
| Bangui | 11 | `192.168.11.0/24` | `192.168.11.254` |
| Bangui | 22 | `192.168.22.0/24` | `192.168.22.254` |
| Bangui | 33 | `192.168.33.0/24` | `192.168.33.254` |
| Abidjan | 44 | `192.168.44.0/24` | `192.168.44.254` |
| Abidjan | 55 | `192.168.55.0/24` | `192.168.55.254` |
| Abidjan | 66 | `192.168.66.0/24` | `192.168.66.254` |

## Contenu du depot

- `1 - Configs/R1.cfg` : routeur du site Bangui
- `1 - Configs/R2.cfg` : routeur du site Abidjan
- `1 - Configs/ISP.cfg` : routeur operateur (transit)
- `1 - Configs/S1.cfg` : switch du site Bangui
- `1 - Configs/S2.cfg` : switch du site Abidjan
- `2 - Results/` : captures de validation

## Validation et resultats

### Tables de routage

**R1**

![Table de routage R1](./2%20-%20Results/Table_de_routage_R1.png)

**R2**

![Table de routage R2](./2%20-%20Results/Table_de_routage_R2.png)

### Tests de connectivite

**Ping inter-sites (PC1 -> PC6)**

![Ping PC1 vers PC6](./2%20-%20Results/Ping_PC1_PC6.png)

**Traceroute inter-sites via tunnel GRE**

![Traceroute Site1 vers Site2](./2%20-%20Results/Traceroute_Site1_Site2.png)

### Captures Wireshark

**Flux WAN cote R1 vers ISP**

![Capture R1 vers ISP](./2%20-%20Results/Capture_R1_ISP.png)

**Flux WAN cote R2 vers ISP**

![Capture R2 vers ISP](./2%20-%20Results/Capture_R2_ISP.png)

**Flux LAN cote Bangui (S1 vers R1)**

![Capture S1 vers R1](./2%20-%20Results/Capture_S1_R1.png)

**Flux LAN cote Abidjan (S2 vers R2)**

![Capture S2 vers R2](./2%20-%20Results/Capture_S2_R2.png)

## Problemes et plan de troubleshooting

### Problemes frequents observes

- **Tunnel GRE down/down** : source/destination tunnel incorrectes, interface WAN indisponible ou route vers peer absente.
- **Ping inter-sites KO mais WAN OK** : routes statiques LAN distants absentes sur `R1`/`R2`.
- **VLANs locaux non joignables** : trunk mal configure (`dot1q`) ou VLAN non cree sur le switch.
- **Un seul sens fonctionne** : route retour manquante sur le routeur distant.
- **Aucun trafic GRE visible dans Wireshark** : encapsulation non active car le tunnel ne monte pas.

### Plan de diagnostic (ordre recommande)

1. **Verifier l'etat des interfaces WAN**
   - `show ip interface brief`
   - Confirmer que `e0/0` est `up/up` sur `R1` et `R2`.

2. **Verifier la reachabilite entre endpoints WAN**
   - Depuis `R1`, ping `41.189.96.2`
   - Depuis `R2`, ping `41.78.120.2`

3. **Verifier l'etat du tunnel GRE**
   - `show interface tunnel0`
   - `show ip interface brief`
   - Statut attendu : `Tunnel0 up/up` des deux cotes.

4. **Controler les routes statiques**
   - `show ip route`
   - Confirmer les routes vers les reseaux distants via `10.10.10.1/10.10.10.2`.

5. **Verifier le trunk et les VLANs**
   - Sur `S1`/`S2` : `show vlan brief`, `show interfaces trunk`
   - Sur `R1`/`R2` : verifier les sous-interfaces `e0/1.X` et `encapsulation dot1q`.

6. **Valider la connectivite de bout en bout**
   - Ping entre hotes de VLANs differents inter-sites (ex: `PC1 -> PC6`)
   - Traceroute pour confirmer le passage par tunnel.

7. **Confirmer l'encapsulation GRE par capture**
   - Capture sur lien WAN (`R1-ISP` ou `R2-ISP`) avec filtre GRE
   - Verifier que les paquets internes sont encapsules dans GRE.

### Commandes utiles (resume)

- `show ip interface brief`
- `show interface tunnel0`
- `show ip route`
- `show running-config interface tunnel0`
- `show vlan brief`
- `show interfaces trunk`

## Auteur

- **Nelson Bandos**
- Administrateur Reseau et Securite
- Abidjan, Cote d'Ivoire

---