# Projet USS Enterprise-D – Serveur Web & VM Clients (starwarisbetter.lan)

[![Status](https://img.shields.io/badge/status-draft-orange)]()

## Sommaire
- [Contexte & objectifs](#contexte--objectifs)
- [Prérequis & variables](#prérequis--variables)
- [1. Installation des VMs](#1-installation-des-machines-virtuelles)
- [2. Gestion des droits utilisateurs](#2-gestion-des-droits-utilisateurs)
- [3. Dépôts & installation des services](#3-dépôts--installation-des-services)
- [4. Configuration réseau / DHCP / DNS](#4-configuration-réseau--dhcp--dns)
- [5. Nginx / PHP / Cockpit / phpLDAPadmin](#5-nginx--php--cockpit--phpldapadmin)
- [6. FTP sécurisé (ProFTPD)](#6-ftp-sécurisé-proftpd)
- [7. MariaDB / PHP / LDAP](#7-mariadb--php--ldap)
- [8. Pare-feu & sécurité](#8-pare-feu--sécurité)
- [9. Export VM / Sauvegarde](#9-export-vm--sauvegarde)
- [10. Utilisation pour `jean-luc-picard`](#10-utilisation-pour-jean-luc-picard)
- [11. Tests & vérifications](#11-tests--vérifications)
- [12. GitHub — bonnes pratiques & .gitignore](#12-github---bonnes-pratiques--gitignore)

---

## Contexte & objectifs

La Fédération veut deux VM Debian :
- **Serveur** (CLI) : DHCP/DNS, Nginx (HTTPS), PHP7+PHP8 (FPM), MariaDB, LDAP, FTP (TLS), Cockpit, phpMyAdmin/phpLDAPAdmin.
- **Client** (GUI) : tests web.

Domaines (résolus sur la LAN) :
- `www8.starwarisbetter.lan` → site en PHP8  
- `www7.starwarisbetter.lan` → site en PHP7  
- `php.starwarisbetter.lan` → phpMyAdmin  
- `admin.starwarisbetter.lan` → Cockpit (administration)  
- `ldap.starwarisbetter.lan` → phpLDAPadmin

Contraintes :
- Pas de polkit. Pas de compte sudo global. On donne à `jean-luc-picard` la propriété des fichiers de configuration liés au projet. **Ne pas committer de clés privées ni de secrets dans Git.**

---

## Prérequis & variables (à adapter)

- Hyperviseur : VirtualBox / VMware / Proxmox (export OVF/OVA possible)
- ISO Debian (stable)
- IPs d'exemple (adapter) :
  - WAN serveur : `192.168.10.10`
  - LAN serveur : `128.16.10.9`
  - Plage DHCP LAN : `128.16.10.11-128.16.10.200`
- Domaine interne : `starwarisbetter.lan`

---

## 1. Installation des Machines Virtuelles

### VM Serveur (Debian CLI)
- RAM : 2 Go  
- CPU : 2 vCPU  
- Disque : 32 Go  
- Réseaux : 2 cartes — WAN (bridge), LAN (host-only)

### VM Cliente (Debian GUI)
- RAM : 2 Go  
- CPU : 2 vCPU  
- Disque : 16 Go  
- Connectée au LAN du serveur

### Exemple `/etc/network/interfaces` (serveur)
```ini
# WAN
auto ens33
iface ens33 inet static
    address 192.168.10.10
    gateway 192.168.10.1
    netmask 255.255.255.0

# LAN
auto ens37
iface ens37 inet static
    address 128.16.10.9
    netmask 255.255.255.0
