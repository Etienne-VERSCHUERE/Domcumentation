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
yaml
Copier le code

👉 Ici, le dernier ``` ferme bien le bloc, donc ton Markdown reprend normalement après.

---

## 🚀 Astuce GitHub
Si tu veux **tester rapidement ton Markdown** avant de le pousser :
- Copie ton texte → colle-le dans [StackEdit](https://stackedit.io/app) ou [Dillinger](https://dillinger.io/).  
- Tu verras le rendu direct et tu pourras corriger les blocs non fermés.

---

Veux-tu que je **reprenne ton fichier complet** et que je le corrige pour que tous les blocs soient bien formatés (`bash`, `ini`, `nginx`, etc.) ? Ça t’éviterait de devoir les repasser un par un.






Vous avez dit :
oui ferme bien les blocs


ChatGPT a dit :
Parfait 🚀
J’ai repris ton Markdown et j’ai fermé correctement tous les blocs de code. J’ai aussi ajouté les bons langages (bash, ini, nginx, sql) pour que GitHub fasse une jolie coloration syntaxique.

Voici ton fichier corrigé, prêt à coller dans ton README.md :

markdown
Copier le code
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
2. Gestion des droits utilisateurs
bash
Copier le code
# Création de l'utilisateur
useradd -m -s /bin/bash jean-luc-picard
passwd jean-luc-picard

# Donner la propriété des fichiers critiques
chown -R jean-luc-picard /etc/nginx /etc/php /etc/mysql /etc/ldap /etc/proftpd

# Restreindre les droits en lecture/écriture
chmod -R 750 /etc/nginx /etc/php /etc/mysql /etc/ldap /etc/proftpd
3. Dépôts & installation des services
bash
Copier le code
# Ajout des dépôts récents (exemple Nginx)
echo "deb http://nginx.org/packages/debian/ bookworm nginx" >> /etc/apt/sources.list.d/nginx.list
wget -O - https://nginx.org/keys/nginx_signing.key | apt-key add -

apt update && apt install -y \
    nginx mariadb-server php7.4-fpm php8.2-fpm \
    proftpd openssl slapd ldap-utils \
    cockpit cockpit-pcp phpldapadmin phpmyadmin
4. Configuration réseau / DHCP / DNS
Exemple de configuration DHCP pour dnsmasq :

ini
Copier le code
interface=ens37
dhcp-range=128.16.10.11,128.16.10.200,12h
domain=starwarisbetter.lan
dhcp-option=3,128.16.10.9
Exemple zone DNS BIND9 :

ini
Copier le code
$TTL 86400
@   IN  SOA server.starwarisbetter.lan. admin.starwarisbetter.lan. (
        20250101  ; Serial
        3600      ; Refresh
        1800      ; Retry
        604800    ; Expire
        86400 )   ; Minimum TTL

@       IN  NS    server.starwarisbetter.lan.
server  IN  A     128.16.10.9
www7    IN  A     128.16.10.9
www8    IN  A     128.16.10.9
php     IN  A     128.16.10.9
admin   IN  A     128.16.10.9
ldap    IN  A     128.16.10.9
5. Nginx / PHP / Cockpit / phpLDAPadmin
Exemple VirtualHost Nginx :

nginx
Copier le code
server {
    listen 443 ssl;
    server_name www7.starwarisbetter.lan;

    root /var/www/www7;
    index index.php;

    ssl_certificate     /etc/ssl/certs/starwarisbetter.crt;
    ssl_certificate_key /etc/ssl/private/starwarisbetter.key;

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/var/run/php/php7.4-fpm.sock;
    }
}
6. FTP sécurisé (ProFTPD)
Extrait de config :

ini
Copier le code
<IfModule mod_tls.c>
  TLSEngine                  on
  TLSLog                     /var/log/proftpd/tls.log
  TLSProtocol                TLSv1.2
  TLSRSACertificateFile      /etc/ssl/certs/starwarisbetter.crt
  TLSRSACertificateKeyFile   /etc/ssl/private/starwarisbetter.key
  TLSOptions                 NoCertRequest
  TLSVerifyClient            off
</IfModule>
7. MariaDB / PHP / LDAP
sql
Copier le code
CREATE DATABASE starfleet;
CREATE USER 'picard'@'localhost' IDENTIFIED BY 'makeitso';
GRANT ALL PRIVILEGES ON starfleet.* TO 'picard'@'localhost';
FLUSH PRIVILEGES;
8. Pare-feu & sécurité
bash
Copier le code
iptables -A INPUT -p tcp --dport 22 -j ACCEPT
iptables -A INPUT -p tcp --dport 443 -j ACCEPT
iptables -A INPUT -p tcp --dport 80 -j ACCEPT
iptables -A INPUT -p tcp --dport 21 -j ACCEPT
iptables -A INPUT -p tcp --dport 53 -j ACCEPT
iptables -A INPUT -p udp --dport 53 -j ACCEPT
iptables -A INPUT -p tcp --dport 389 -j ACCEPT
iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
9. Export VM / Sauvegarde
Export OVF (VirtualBox) :

bash
Copier le code
VBoxManage export "ServeurDebian" -o ServeurDebian.ova
10. Utilisation pour jean-luc-picard
Connexion SSH possible uniquement avec sa clé publique.

Peut éditer les fichiers de config des services.

Peut redémarrer les services via systemctl --user ou en accédant directement aux fichiers PID.

11. Tests & vérifications
bash
Copier le code
# Vérifier Nginx
curl -k https://www7.starwarisbetter.lan

# Vérifier LDAP
ldapsearch -x -LLL -H ldap://ldap.starwarisbetter.lan -b dc=starwarisbetter,dc=lan
