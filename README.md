# SAÉ 501 – Infrastructure WSL2025 (Groupe 4)

Projet de BUT Réseaux & Télécommunications, 3e année (IUT Nord Franche-Comté, décembre 2026).
Conception, déploiement et présentation d'une infrastructure multi-sites complète, inspirée de l'épreuve
« Administration des systèmes et réseaux » des WorldSkills France.

## Contexte

L'entreprise fictive WSL2025 relie trois sites :

- **Site HQ** : cœur de réseau Cisco redondant, Active Directory, PKI, messagerie, VPN, DMZ, supervision
- **Site Remote** : succursale reliée par un MAN privé, avec son propre domaine AD
- **Site Internet** : DNS public, autorité de certification racine, serveur web en haute disponibilité

## Technologies

| Domaine | Technologies |
|---|---|
| Réseau | VLAN, VTPv2, LACP, Rapid-PVST, HSRP, OSPF, BGP (eBGP/iBGP), VRF, NAT/PAT |
| Matériel | Cisco 1941/2901, Catalyst 3750v2 et 2960, ISR1000 et WLC 9800 virtuels |
| Virtualisation | VMware ESXi, Proxmox VE |
| Windows | AD DS (forêt + domaines enfants), AD CS, GPO, DFS, IIS, RDS |
| Linux | bind, DHCP, OpenVPN, Postfix/Dovecot, Roundcube, Samba, LVM, iSCSI, ZFS, nftables, Docker |
| Automatisation | Ansible, supervision |
| Gestion de projet | Vikunja (Kanban, Gantt), GitHub |

## Équipe

| Membre | Parcours | Rôle |
|---|---|---|
| Ayoub ERRAJIFI | Pilotage de projet | Chef de projet, réseau (HSRP) |
| Amine FELFEL | Pilotage de projet | Plan d'adressage, routage, appel d'offre |
| Amélia CASCIARO | Cybersécurité | Simulations, switching |
| Aya SIFI | Cybersécurité | DMZ, services |
| Mathéo DURPOIX | Cybersécurité | Virtualisation, switching, NAT |

## Dashboard des configurations

État de chaque équipement. Mettre à jour la ligne à chaque commit de configuration.

| Équipement | Rôle | Responsable | Fichier | Version | État |
|---|---|---|---|---|---|
| WANRTR | Routeur fournisseur (VRF INET/MAN) | Mathéo, Ayoub, Amine | [configs/reseau/WANRTR.txt](configs/reseau/WANRTR.txt) | v1 (brouillon OSPF/BGP) | 🟨 En cours |
| EDGE1 | Routeur de bordure HQ | Mathéo, Ayoub, Amine | [configs/reseau/EDGE1.txt](configs/reseau/EDGE1.txt) | v1 (brouillon OSPF/BGP) | 🟨 En cours |
| EDGE2 | Routeur de bordure HQ | Mathéo, Ayoub, Amine | [configs/reseau/EDGE2.txt](configs/reseau/EDGE2.txt) | v1 (brouillon OSPF/BGP) | 🟨 En cours |
| CORESW1 | Cœur L3 | Amélia, Mathéo, Ayoub | [configs/reseau/CORESW1.txt](configs/reseau/CORESW1.txt) | v0 (simulé sous Packet Tracer) | 🟨 En cours |
| CORESW2 | Cœur L3 | Amélia, Mathéo, Ayoub | [configs/reseau/CORESW2.txt](configs/reseau/CORESW2.txt) | v0 (simulé sous Packet Tracer) | 🟨 En cours |
| ACCSW1 | Accès | Amélia, Mathéo | [configs/reseau/ACCSW1.txt](configs/reseau/ACCSW1.txt) | v0 (simulé sous Packet Tracer) | 🟨 En cours |
| ACCSW2 | Accès | Amélia, Mathéo | [configs/reseau/ACCSW2.txt](configs/reseau/ACCSW2.txt) | v0 (simulé sous Packet Tracer) | 🟨 En cours |
| REMFW | Pare-feu Remote (ISR1000) | Mathéo | [configs/reseau/REMFW.txt](configs/reseau/REMFW.txt) | v1 (OSPF seulement) | 🟨 En cours |
| DNSSRV | DNS public + Root CA |  | [configs/linux/DNSSRV](configs/linux/DNSSRV) | v0 | ⬜ À faire |
| INETSRV | Web HA + FTPS |  | [configs/linux/INETSRV](configs/linux/INETSRV) | v0 | ⬜ À faire |
| HQINFRASRV | DHCP, VPN, stockage |  | [configs/linux/HQINFRASRV](configs/linux/HQINFRASRV) | v0 | ⬜ À faire |
| HQMAILSRV | Mail, webmail |  | [configs/linux/HQMAILSRV](configs/linux/HQMAILSRV) | v0 | ⬜ À faire |
| HQFW | Pare-feu DMZ | Amélia, Aya | [configs/linux/HQFW](configs/linux/HQFW) | v0 | 🟨 En cours |
| SUPSRV | Supervision |  | [configs/linux/SUPSRV](configs/linux/SUPSRV) | v0 | ⬜ À faire |
| DCWSL | Racine de forêt wsl2025.org |  | [configs/windows/DCWSL](configs/windows/DCWSL) | v0 | ⬜ À faire |
| HQDCSRV | AD hq, ADCS, GPO |  | [configs/windows/HQDCSRV](configs/windows/HQDCSRV) | v0 | ⬜ À faire |
| HQWEBSRV | IIS + RDS |  | [configs/windows/HQWEBSRV](configs/windows/HQWEBSRV) | v0 | ⬜ À faire |
| REMDCSRV | AD rem, DHCP, DFS |  | [configs/windows/REMDCSRV](configs/windows/REMDCSRV) | v0 | ⬜ À faire |
| REMINFRASRV | Tolérance de panne Remote |  | [configs/windows/REMINFRASRV](configs/windows/REMINFRASRV) | v0 | ⬜ À faire |

Légende : ⬜ À faire · 🟨 En cours · 🟦 En test · ✅ Validé

## Avancement (mis à jour le 08/12/2026)

| Jalon | Sujet | Responsable | État |
|---|---|---|---|
| 1 | Carte mentale | Amine | ✅ Rendu |
| 2 | Kanban Vikunja | Ayoub | ✅ Rendu |
| 3 | Gantt Vikunja | Ayoub | 🟨 Dépôt quotidien |
| 4 | Dashboard des configurations | Ayoub | 🟨 Mis à jour en continu |
| 5 | Plan d'adressage IP + DNS + VLAN | Amine, Mathéo, Ayoub | ✅ Rendu |
| 7 | Simulation VLAN (Packet Tracer) | Amélia | ✅ Fait |
| 8 | Simulation OSPF/BGP (GNS3) | Amélia | 🟨 En cours |
| 12 | OSPF/BGP sur les routeurs | Mathéo, Ayoub, Amine | 🟨 En cours |
| 13–14 | HSRP cœurs et EDGE | Mathéo, Ayoub | 🟨 En cours |
| 16 | Accès DMZ | Amélia, Aya | 🟨 En cours |
| — | Proxmox (sites Internet et Remote) | Mathéo | 🟨 En cours |

## Organisation du dépôt

```
docs/               plan d'adressage, schémas
configs/reseau/     configurations Cisco (show running-config)
configs/linux/      fichiers de configuration des serveurs Linux
configs/windows/    scripts PowerShell et exports Windows
ansible/            inventaire et playbooks
gestion-projet/     comptes rendus, captures Kanban et Gantt
```

## Règles du dépôt

- **Aucun secret** : mots de passe et clés remplacés par `<SECRET>` (voir `.gitignore`).
- **Un commit par modification de configuration**, avec un message clair :
  `EDGE1 : ajout HSRP VLAN 30`, `HQDCSRV : modèles de certificats ADCS`.
- Mettre à jour la ligne de l'équipement dans le dashboard à chaque commit.
