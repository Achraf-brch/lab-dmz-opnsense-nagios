# Lab LAN / DMZ avec OPNsense, Docker et Nagios

Projet personnel réalisé sous VMware Workstation. Un pare-feu OPNsense sépare le réseau d'administration (LAN) de la DMZ, où tourne un serveur web Nginx dans Docker. Nagios Core surveille l'ensemble.

![Schéma réseau](https://abouaricha.alwaysdata.net/fichiers/schema_reseau_prj_1.png)

## Machines

| Machine | Adresse | Rôle |
|---|---|---|
| fw-opnsense | 192.168.10.254 (LAN), 192.168.20.254 (DMZ) | Routage et filtrage |
| srv-nagios | 192.168.10.10 | Debian 13, Nagios Core |
| srv-docker | 192.168.20.20 | Debian 13, Docker, Nginx, agent NRPE |
| Poste admin | 192.168.10.1 | Windows, accès SSH et web |

## Flux autorisés

| Source | Destination | Protocole | Usage |
|---|---|---|---|
| LAN (192.168.10.0/24) | 192.168.20.20 | TCP 22 | Administration SSH |
| 192.168.10.10 | 192.168.20.20 | ICMP | Disponibilité de l'hôte |
| 192.168.10.10 | 192.168.20.20 | TCP 80 | Sonde web Nginx |
| 192.168.10.10 | 192.168.20.20 | TCP 5666 | Métriques système (NRPE) |
| 192.168.10.10 | 192.168.10.254 | TCP 443 | Interface OPNsense |

La DMZ ne peut initier aucune connexion vers le LAN.

## Fichiers de configuration

- [hosts.cfg](config/srv-nagios/hosts.cfg) : machines surveillées
- [services.cfg](config/srv-nagios/services.cfg) : services surveillés
- [commands.cfg](config/srv-nagios/commands.cfg) : commandes personnalisées
- [lab-checks.cfg](config/srv-docker/lab-checks.cfg) : seuils des sondes NRPE

## Tests d'alerte

J'ai rempli le disque de srv-docker pour vérifier que les seuils se déclenchent (`-w 20% -c 10%`).

| État | Commande | Espace libre |
|---|---|---|
| OK | aucune | 89,3 % |
| WARNING | `fallocate -l 13G /root/test-stockage.bin` | 15,3 % |
| CRITICAL | `fallocate -l 15G /root/test-stockage.bin` | 3,9 % |

![Alerte CRITICAL dans Nagios](https://abouaricha.alwaysdata.net/fichiers/nagios-critical.png)

## Problèmes rencontrés

- `check_https` n'existe pas : j'utilise `check_http` avec `-S -p 443`.
- `Connection refused` sur le port 443 de srv-docker : Nginx écoute sur le port 80.
- NRPE demande l'agent `nagios-nrpe-server` en DMZ et `nagios-nrpe-plugin` sur le serveur Nagios.
- Message « Logged in as ? » dans Nagios : corrigé avec l'authentification HTTP Digest dans Apache.
