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
Création des groupes et de l'utilisateur
bash
Copier le code
groupadd starfleet-admin
groupadd ftp
useradd -m -G starfleet-admin,ftp jean-luc-picard
Donner la propriété des dossiers du projet à jean-luc-picard
But : permettre à l'utilisateur d'éditer configs et fichiers web sans polkit/sudo.
Attention : redémarrer/contrôler systemd reste une action root (voir options en fin).

bash
Copier le code
# Répertoires de configuration (édition possible)
chown -R jean-luc-picard:starfleet-admin /etc/nginx /etc/php /etc/ldap /etc/proftpd /etc/bind /etc/dhcp

# Sites web
chown -R jean-luc-picard:starfleet-admin /var/www/starwarisbetter
chmod -R 750 /var/www/starwarisbetter

# Certificats (lecture contrôlée)
chown -R jean-luc-picard:starfleet-admin /etc/ssl/starwarisbetter
chmod 640 /etc/ssl/starwarisbetter/*

# Logs (lecture/rotation prévue)
chown -R jean-luc-picard:starfleet-admin /var/log/nginx /var/log/proftpd
chmod -R 640 /var/log/nginx /var/log/proftpd
3. Dépôts & installation des services
Installer utilitaires GPG / apt
bash
Copier le code
apt update
apt install -y curl gnupg2 ca-certificates lsb-release debian-archive-keyring
Dépôts / paquets (exemples)
Nginx : dépôt officiel nginx.org

MariaDB : script officiel mariadb_repo_setup

PHP : packages.sury.org/php (permet PHP7.x + PHP8.x)

Extrait des commandes (déposer clés & sources) :

bash
Copier le code
# Nginx
curl -fsSL https://nginx.org/keys/nginx_signing.key | gpg --dearmor \
  -o /usr/share/keyrings/nginx-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/nginx-archive-keyring.gpg] \
  http://nginx.org/packages/debian $(lsb_release -cs) nginx" \
  > /etc/apt/sources.list.d/nginx.list

# MariaDB
curl -LsS https://r.mariadb.com/downloads/mariadb_repo_setup | bash

# PHP Sury
wget -qO - https://packages.sury.org/php/apt.gpg | tee /etc/apt/trusted.gpg.d/sury.gpg
echo "deb https://packages.sury.org/php/ $(lsb_release -sc) main" \
  > /etc/apt/sources.list.d/php.list

apt update && apt upgrade -y
Installer les paquets principaux
bash
Copier le code
apt install -y nginx mariadb-server mariadb-client \
php7.4-fpm php7.4-cli php7.4-mysql \
php8.2-fpm php8.2-cli php8.2-mysql php8.2-xml php8.2-mbstring \
isc-dhcp-server bind9 bind9-utils \
proftpd-basic proftpd-mod-crypto proftpd-mod-ldap \
slapd ldap-utils phpldapadmin libnss-ldapd libpam-ldapd nslcd \
cockpit
4. Configuration réseau / DHCP / DNS
DHCP (/etc/default/isc-dhcp-server)
bash
Copier le code
INTERFACESv4="ens37"
INTERFACESv6=""
DHCP (/etc/dhcp/dhcpd.conf)
conf
Copier le code
default-lease-time 600;
max-lease-time 7200;
authoritative;

subnet 128.16.10.0 netmask 255.255.255.0 {
  range 128.16.10.11 128.16.10.200;
  option routers 128.16.10.1;
  option broadcast-address 128.16.10.255;
  option domain-name "starwarisbetter.lan";
  option domain-name-servers 128.16.10.9;
}
Activer/démarrer :

bash
Copier le code
systemctl enable isc-dhcp-server
systemctl restart isc-dhcp-server
DNS (Bind9) — /etc/bind/named.conf.options
conf
Copier le code
options {
    directory "/var/cache/bind";
    listen-on { 127.0.0.1; 128.16.10.9; };
    allow-query { 127.0.0.1; 128.16.10.0/24; };
    recursion yes;
    allow-recursion { 128.16.10.0/24; };
    dnssec-validation no;
};
Zone file /etc/bind/db.starwarisbetter.lan
conf
Copier le code
$TTL 604800
@ IN SOA ns1.starwarisbetter.lan. admin.starwarisbetter.lan. (
  2025090301 ; Serial
  604800     ; Refresh
  86400      ; Retry
  2419200    ; Expire
  604800 )   ; Negative Cache TTL

@ IN NS ns1.starwarisbetter.lan.
ns1 IN A 128.16.10.9
www7 IN A 128.16.10.9
www8 IN A 128.16.10.9
php IN A 128.16.10.9
admin IN A 128.16.10.9
ldap IN A 128.16.10.9
Relancer bind :

bash
Copier le code
systemctl restart bind9
5. Nginx / PHP / Cockpit / phpLDAPadmin
Structure des répertoires web
bash
Copier le code
mkdir -p /var/www/starwarisbetter/{www8,www7,phpmyadmin,admin}
chown -R jean-luc-picard:starfleet-admin /var/www/starwarisbetter
chmod -R 750 /var/www/starwarisbetter
Snippet fastcgi (si absent)
/etc/nginx/snippets/fastcgi-php.conf

nginx
Copier le code
fastcgi_split_path_info ^(.+\.php)(/.+)$;
fastcgi_index index.php;
include fastcgi_params;
fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
fastcgi_param PATH_INFO $fastcgi_path_info;
Exemple www8 (PHP8) /etc/nginx/sites-available/www8.conf
nginx
Copier le code
server {
    listen 443 ssl;
    server_name www8.starwarisbetter.lan;

    ssl_certificate /etc/ssl/starwarisbetter/starwarisbetter.crt;
    ssl_certificate_key /etc/ssl/starwarisbetter/starwarisbetter.key;

    root /var/www/starwarisbetter/www8;
    index index.php index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php8.2-fpm.sock;
    }
}
Exemple www7 (PHP7) /etc/nginx/sites-available/www7.conf
nginx
Copier le code
server {
    listen 443 ssl;
    server_name www7.starwarisbetter.lan;

    ssl_certificate /etc/ssl/starwarisbetter/starwarisbetter.crt;
    ssl_certificate_key /etc/ssl/starwarisbetter/starwarisbetter.key;

    root /var/www/starwarisbetter/www7;
    index index.php index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php7.4-fpm.sock;
    }
}
phpMyAdmin /etc/nginx/sites-available/phpmyadmin.conf
(adapte le root selon ton installation)

nginx
Copier le code
server {
    listen 443 ssl;
    server_name php.starwarisbetter.lan;

    ssl_certificate /etc/ssl/starwarisbetter/starwarisbetter.crt;
    ssl_certificate_key /etc/ssl/starwarisbetter/starwarisbetter.key;

    root /var/www/starwarisbetter/phpmyadmin;
    index index.php;

    location / {
        try_files $uri $uri/ =404;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php8.2-fpm.sock;
    }
}
Cockpit (admin) /etc/nginx/sites-available/admin.conf
Cockpit tourne sur 127.0.0.1:9090 par défaut — on reverse proxy via nginx :

nginx
Copier le code
server {
    listen 443 ssl;
    server_name admin.starwarisbetter.lan;

    ssl_certificate /etc/ssl/starwarisbetter/starwarisbetter.crt;
    ssl_certificate_key /etc/ssl/starwarisbetter/starwarisbetter.key;

    location / {
        proxy_pass https://127.0.0.1:9090/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
phpLDAPadmin /etc/nginx/sites-available/ldap.conf
(phpLDAPadmin sur Debian est souvent sous /usr/share/phpldapadmin)

nginx
Copier le code
server {
    listen 443 ssl;
    server_name ldap.starwarisbetter.lan;

    ssl_certificate /etc/ssl/starwarisbetter/starwarisbetter.crt;
    ssl_certificate_key /etc/ssl/starwarisbetter/starwarisbetter.key;

    root /usr/share/phpldapadmin;
    index index.php;

    location / {
        try_files $uri $uri/ =404;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php8.2-fpm.sock;
    }
}
Activer les sites et recharger nginx :

bash
Copier le code
ln -s /etc/nginx/sites-available/*.conf /etc/nginx/sites-enabled/
nginx -t && systemctl reload nginx
Certificat SSL auto-signé (exemple)
bash
Copier le code
mkdir -p /etc/ssl/starwarisbetter
openssl req -x509 -nodes -days 365 -newkey rsa:4096 \
  -keyout /etc/ssl/starwarisbetter/starwarisbetter.key \
  -out /etc/ssl/starwarisbetter/starwarisbetter.crt \
  -subj "/C=FR/ST=Paris/L=Paris/O=Starfleet/OU=IT/CN=starwarisbetter.lan"
chown -R jean-luc-picard:starfleet-admin /etc/ssl/starwarisbetter
chmod 640 /etc/ssl/starwarisbetter/*
6. FTP sécurisé (ProFTPD)
Chroot sur /var/www

TLS activé, passive ports 40000-40100

Auth LDAP prêt (mod_ldap), activation ultérieure

Fichier majeur : /etc/proftpd/proftpd.conf (extrait TLS + DefaultRoot)

conf
Copier le code
ServerName "ProFTPD Starfleet"
DefaultRoot /var/www
RequireValidShell off

<IfModule mod_tls.c>
  TLSEngine on
  TLSLog /var/log/proftpd/tls.log
  TLSProtocol TLSv1.2 TLSv1.3
  TLSRSACertificateFile /etc/ssl/starwarisbetter/starwarisbetter.crt
  TLSRSACertificateKeyFile /etc/ssl/starwarisbetter/starwarisbetter.key
  TLSOptions NoCertRequest
  TLSRequired on
</IfModule>

PassivePorts 40000 40100
Activer / démarrer :

bash
Copier le code
systemctl enable proftpd
systemctl restart proftpd
7. MariaDB / PHP / LDAP
Installer MariaDB, sécuriser avec mysql_secure_installation.

PHP7 + PHP8 : deux pools FPM distincts (php7.4-fpm, php8.2-fpm).

LDAP (slapd) : base dc=starwarisbetter,dc=lan, OU : people, groups, admin.

phpLDAPadmin configuré via /etc/phpldapadmin/config.php.

Exemples d’entrées LDIF (création OU) :

ldif
Copier le code
dn: ou=people,dc=starwarisbetter,dc=lan
objectClass: organizationalUnit
ou: people

dn: ou=groups,dc=starwarisbetter,dc=lan
objectClass: organizationalUnit
ou: groups

dn: ou=admin,dc=starwarisbetter,dc=lan
objectClass: organizationalUnit
ou: admin
8. Pare-feu & sécurité
Ports à autoriser sur la VM serveur (adapter) :

Service	Port / Proto
HTTP/HTTPS	80 / 443 (tcp)
FTP passive	40000-40100 (tcp)
FTP command	21 (tcp)
DNS	53 (udp/tcp)
LDAP	389 (tcp)
DHCP	67/68 (udp)
Cockpit	9090 (tcp)

Exemple UFW (si utilisé) :

bash
Copier le code
ufw allow 443/tcp
ufw allow 80/tcp
ufw allow 53
ufw allow proto udp from any to any port 67:68
ufw allow 21/tcp
ufw allow 40000:40100/tcp
ufw enable
Ne commite jamais les clés privées ou mots de passe dans ton repo.

9. Export VM & sauvegarde
Export VM
Depuis l’hyperviseur : Export OVF / OVA (VirtualBox / VMware / Proxmox).

Sauvegarde automatique (exemple)
Fichier /usr/local/bin/backup-server.sh :

bash
Copier le code
#!/bin/bash
OUTDIR=/backup
mkdir -p "$OUTDIR"
tar -czf "$OUTDIR/starwarisbetter_$(date +%F).tar.gz" \
    /etc/nginx /etc/php /etc/mysql /etc/ldap /var/www /etc/proftpd /etc/bind /etc/dhcp
Cron (éditer crontab root) :

cron
Copier le code
0 2 * * * /usr/local/bin/backup-server.sh
10. Utilisation pour jean-luc-picard
Rappel : tu peux éditer les fichiers que tu possèdes. Les opérations systemctl (start/stop/restart) demandent des privilèges root. Voir options ci-dessous.

Éditer une configuration nginx
bash
Copier le code
# en tant que jean-luc-picard
nano /etc/nginx/sites-available/www8.conf
# tester
nginx -t
# recharger (nécessite privilèges root)
# sudo systemctl reload nginx   <-- si sudo autorisé
Vérifier services (statut)
bash
Copier le code
systemctl status nginx
systemctl status php8.2-fpm
systemctl status php7.4-fpm
systemctl status mariadb
systemctl status slapd
systemctl status proftpd
systemctl status bind9
systemctl status isc-dhcp-server
systemctl status cockpit
Logs utiles
bash
Copier le code
# Nginx
tail -f /var/log/nginx/error.log

# ProFTPD TLS log
tail -f /var/log/proftpd/tls.log
Actions fréquentes (exemples)
éditer un site → nano /etc/nginx/sites-available/www8.conf

modifier un fichier php → nano /var/www/starwarisbetter/www8/index.php

lancer une sauvegarde manuelle → sudo /usr/local/bin/backup-server.sh (root requis si /backup root-owned)

11. Tests & vérifications
Vérifier résolution DNS locale
bash
Copier le code
dig @127.0.0.1 www8.starwarisbetter.lan A +short
# devrait renvoyer 128.16.10.9
Tester HTTPS (accepter auto-signé)
bash
Copier le code
curl -Ik https://www8.starwarisbetter.lan
curl -Ik https://admin.starwarisbetter.lan   # cockpit (reverse proxy)
curl -Ik https://ldap.starwarisbetter.lan    # phpLDAPadmin
Requête LDAP
bash
Copier le code
ldapsearch -x -H ldap://127.0.0.1 -b "dc=starwarisbetter,dc=lan" "(objectclass=*)"
Connexion FTP (TLS) (exemple avec lftp)
bash
Copier le code
lftp -u <user>,<pass> -e "set ftp:ssl-force true; set ftp:ssl-protect-data true; set ssl:verify-certificate no; ls" ftp://128.16.10.9
12. GitHub — bonnes pratiques & .gitignore
Ne pas pousser : clés privées, backups, logs, mots de passe, DB dumps.

Exemple .gitignore à placer à la racine du repo :

bash
Copier le code
# Secrets / certs
/etc/ssl/*
*.key
*.pem

# Backups
/backup/
/var/backups/

# Logs
/var/log/
*.log

# OS / editor
.DS_Store
*.swp
Sanitiser les fichiers avant commit : pour chaque fichier de config que tu veux partager, créer un exemplaire sanitized :

bash
Copier le code
cp /etc/nginx/sites-available/www8.conf ./doc/configs/nginx.www8.conf.example
# retirer les clefs privées, les mots de passe, IP sensibles
Option pour permettre l’exécution contrôlée de systemctl sans donner sudo complet
Si tu dois absolument permettre à jean-luc-picard de redémarrer/recharger certains services sans donner un compte sudo complet, la méthode sécurisée est d’ajouter un fichier dans /etc/sudoers.d/ autorisant uniquement des commandes précises (NOPASSWD). Exemple :

Fichier /etc/sudoers.d/starfleet-systemctl (éditer en root avec visudo -f /etc/sudoers.d/starfleet-systemctl) :

bash
Copier le code
# Permet uniquement ces commandes systemctl pour jean-luc-picard, sans mot de passe
jean-luc-picard ALL=(root) NOPASSWD: /bin/systemctl restart nginx, /bin/systemctl reload nginx, /bin/systemctl restart php8.2-fpm, /bin/systemctl restart php7.4-fpm, /bin/systemctl restart mariadb, /bin/systemctl restart slapd, /bin/systemctl restart proftpd, /bin/systemctl restart bind9, /bin/systemctl restart isc-dhcp-server, /bin/systemctl restart cockpit
Ceci contourne l’absence de sudo global en donnant un droit très limité et traçable. Si tu veux rester sans aucun privilège pour l’utilisateur, alors il faut que les redémarrages soient faits par l’administrateur root.

Fichiers de configuration principaux (à sauvegarder / documenter)
swift
Copier le code
/etc/apt/sources.list
/etc/network/interfaces
/etc/default/isc-dhcp-server
/etc/dhcp/dhcpd.conf
/etc/bind/named.conf.options
/etc/bind/db.starwarisbetter.lan
/etc/proftpd/proftpd.conf
/etc/nginx/nginx.conf
/etc/nginx/sites-available/*.conf
/etc/ssl/starwarisbetter/*
/usr/share/phpldapadmin/*  (ou /var/www/phpLDAPadmin selon install)
