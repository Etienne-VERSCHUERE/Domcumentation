# Guide d’installation & de configuration — _Starfleet Stack_ (Debian VM)

> Ce document met en forme, structure et clarifie ton texte d’origine en un guide Markdown prêt à l’emploi. Les exemples utilisent **Debian** en VM, un LAN **128.16.10.0/24**, et le domaine **`starwarisbetter.lan`** (à adapter à ton infra).

---

## Sommaire

1. [Pré-requis VM & réseau](#pré-requis-vm--réseau)  
2. [Groupes, domaine & polkit](#groupes-domaine--polkit)  
3. [Commandes `pkexec` usuelles](#commandes-pkexec-usuelles)  
4. [Plan d’adressage & interfaces](#plan-dadressage--interfaces)  
5. [Dépôts officiels & paquets](#dépôts-officiels--paquets)  
6. [Installation des services](#installation-des-services)  
7. [DHCP — ISC DHCP Server](#dhcp--isc-dhcp-server)  
8. [DNS — BIND9](#dns--bind9)  
9. [FTP — ProFTPD + TLS](#ftp--proftpd--tls)  
10. [Nginx + PHP (multi-FPM)](#nginx--php-multi-fpm)  
11. [MariaDB](#mariadb)  
12. [LDAP + phpLDAPadmin](#ldap--phpldapadmin)  
13. [Fichiers de configuration suivis](#fichiers-de-configuration-suivis)  
14. [Sécurisation & pare-feu](#sécurisation--pare-feu)  
15. [Notes & points d’attention](#notes--points-dattention)

---

## Pré-requis VM & réseau

- **Installation Debian** en VM (GUI/CLI) — suivre ta doc d’installation habituelle.  
- **Hyperviseur** : ajouter **2 interfaces réseau** :
  - **WAN** en mode *Bridge* (accès Internet).
  - **LAN** en *Host-Only* (le serveur fera **DHCP/DNS** et relayera l’accès).

---

## Groupes, domaine & polkit

### Groupes & domaine
- Groupes à créer : `starfleet-admin`, `ftp`
- Domaine interne : `starwarisbetter.lan` (utilisé pour DNS, certificats, vhosts)

### Installation de polkit
```bash
apt update
apt install -y policykit-1
```

### Règle polkit (droits d’admin projet)
`/etc/polkit-1/rules.d/50-starfleet.rules`
```js
polkit.addRule(function(action, subject) {
  if (subject.isInGroup("starfleet-admin")) {

    // Gérer certains services systemd du projet
    if ((action.id == "org.freedesktop.systemd1.manage-units" ||
         action.id == "org.freedesktop.systemd1.reload-or-restart") &&
        (action.lookup("unit").indexOf("nginx") != -1 ||
         action.lookup("unit").indexOf("php") != -1 ||
         action.lookup("unit").indexOf("mariadb") != -1 ||
         action.lookup("unit").indexOf("slapd") != -1 ||
         action.lookup("unit").indexOf("proftpd") != -1)) {
      return polkit.Result.YES;
    }

    // Gérer le pare-feu
    if (action.id == "org.freedesktop.policykit.exec" &&
       (action.lookup("command") == "/usr/sbin/ufw" ||
        action.lookup("command") == "/sbin/iptables" ||
        action.lookup("command") == "/usr/sbin/nft")) {
      return polkit.Result.YES;
    }

    // Éditer les confs ciblées avec nano/vim
    if (action.id == "org.freedesktop.policykit.exec") {
      var cmd = action.lookup("command");
      if (cmd.startsWith("/usr/bin/nano") || cmd.startsWith("/usr/bin/vim")) {
        if (cmd.indexOf("/etc/nginx/") != -1 ||
            cmd.indexOf("/etc/php/") != -1 ||
            cmd.indexOf("/etc/ldap/") != -1 ||
            cmd.indexOf("/etc/proftpd/") != -1) {
          return polkit.Result.YES;
        }
      }
    }

    // Installer/désinstaller des paquets projet (apt)
    if (action.id == "org.debian.apt.install-or-remove-packages") {
      return polkit.Result.YES;
    }
  }
});
```

---

## Commandes `pkexec` usuelles

```bash
# Redémarrer des services
pkexec systemctl restart nginx
pkexec systemctl restart mariadb

# Éditer la conf Nginx
pkexec nano /etc/nginx/sites-available/www8.conf

# Ouvrir un port au pare-feu
pkexec ufw allow 443/tcp

# Installer un paquet (ex: phpMyAdmin)
pkexec apt install -y phpmyadmin
```

---

## Plan d’adressage & interfaces

> Les IP/interfaces ci-dessous sont **exemples** : adapte à ton infra (noms d’interface, passerelle, netmask).

Édite `/etc/network/interfaces` :
```ini
# WAN
auto ens33
iface ens33 inet static
    address 192.168.10.10
    netmask 255.255.255.0
    gateway 192.168.10.1

# LAN
auto ens37
iface ens37 inet static
    address 128.16.10.9
    netmask 255.255.255.0
```

Lister les interfaces :
```bash
ip a
```

---

## Dépôts officiels & paquets

> Pré-requis outils
```bash
apt install -y curl gnupg2 ca-certificates lsb-release debian-archive-keyring
```

### Nginx (dépôt officiel)
```bash
curl -fsSL https://nginx.org/keys/nginx_signing.key | gpg --dearmor -o /usr/share/keyrings/nginx-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/nginx-archive-keyring.gpg] http://nginx.org/packages/debian $(lsb_release -cs) nginx" \
  | tee /etc/apt/sources.list.d/nginx.list
```

### MariaDB (repo officiel)
```bash
curl -LsS https://r.mariadb.com/downloads/mariadb_repo_setup | bash
apt install -y mariadb-server mariadb-client
```

### PHP (Sury)
```bash
wget -qO - https://packages.sury.org/php/apt.gpg | tee /etc/apt/trusted.gpg.d/sury.gpg >/dev/null
echo "deb https://packages.sury.org/php/ $(lsb_release -sc) main" \
  | tee /etc/apt/sources.list.d/php.list
```

### Mise à jour & installation LEMP
```bash
apt update
apt install -y nginx mariadb-server mariadb-client php8.3 php8.3-fpm php8.3-mysql
```

---

## Installation des services

```bash
# DHCP
apt install -y isc-dhcp-server

# DNS
apt install -y bind9 bind9-utils

# FTP
apt install -y proftpd-basic proftpd-mod-crypto proftpd-mod-ldap

# LDAP
apt install -y slapd ldap-utils
```

> Variante en une ligne :
```bash
apt install -y isc-dhcp-server bind9 bind9-utils proftpd-basic proftpd-mod-crypto proftpd-mod-ldap slapd ldap-utils
```

---

## DHCP — ISC DHCP Server

Carte à desservir : **LAN**.

`/etc/default/isc-dhcp-server` :
```bash
INTERFACESv4="ens37"  # interface LAN
INTERFACESv6=""
```

Sauvegarder & créer la conf :
```bash
mv /etc/dhcp/dhcpd.conf /etc/dhcp/dhcpd.conf.backup
nano /etc/dhcp/dhcpd.conf
```

`/etc/dhcp/dhcpd.conf` :
```conf
default-lease-time 600;
max-lease-time 7200;
authoritative;

# Plage LAN
subnet 128.16.10.0 netmask 255.255.255.0 {
    range 128.16.10.11 128.16.10.200;
    option routers 128.16.10.1;           # passerelle LAN
    option broadcast-address 128.16.10.255;
    option domain-name "starwarisbetter.lan";
    option domain-name-servers 128.16.10.9;
}
```

Activer & vérifier :
```bash
systemctl enable isc-dhcp-server
systemctl restart isc-dhcp-server
systemctl status isc-dhcp-server
```

---

## DNS — BIND9

Sauvegarde & options :
```bash
mv /etc/bind/named.conf.options /etc/bind/named.conf.options.backup
nano /etc/bind/named.conf.options
```

`/etc/bind/named.conf.options` :
```conf
options {
    directory "/var/cache/bind";

    // Écoute uniquement loopback + LAN
    listen-on { 127.0.0.1; 128.16.10.9; };

    // Autoriser le LAN
    allow-query { 127.0.0.1; 128.16.10.0/24; };

    // Résolution récursive limitée au LAN
    recursion yes;
    allow-recursion { 128.16.10.0/24; };

    // Simplifier pour lab (DNSSEC off)
    dnssec-validation no;
};
```

Déclaration de zone :
```bash
cp /etc/bind/db.local /etc/bind/db.starwarisbetter.lan
nano /etc/bind/db.starwarisbetter.lan
```

`/etc/bind/db.starwarisbetter.lan` :
```zone
$TTL    604800
@   IN  SOA ns1.starwarisbetter.lan. admin.starwarisbetter.lan. (
        2025090301 ; Serial
        604800     ; Refresh
        86400      ; Retry
        2419200    ; Expire
        604800 )   ; Negative Cache TTL

; Serveur DNS
@       IN  NS  ns1.starwarisbetter.lan.

; A records
ns1     IN  A   128.16.10.9
www7    IN  A   128.16.10.9
www8    IN  A   128.16.10.9
php     IN  A   128.16.10.9
admin   IN  A   128.16.10.9
```

(Re)charger :
```bash
systemctl restart bind9
systemctl status bind9
```

---

## FTP — ProFTPD + TLS

Répertoire & droits :
```bash
mkdir -p /var/www
chown -R ftp:ftp /var/www
chmod 755 /var/www
```

Certificat TLS :
```bash
mkdir -p /etc/ssl/starwarisbetter
openssl req -new -newkey rsa:4096 -nodes -x509 -days 365 \
  -keyout /etc/ssl/starwarisbetter/starwarisbetter.key \
  -out /etc/ssl/starwarisbetter/starwarisbetter.crt \
  -subj "/C=FR/ST=Starfleet/L=Enterprise/O=Academy/CN=starwarisbetter.lan" \
  -addext "subjectAltName=DNS:starwarisbetter.lan,DNS:www7.starwarisbetter.lan,DNS:www8.starwarisbetter.lan,DNS:php.starwarisbetter.lan,DNS:admin.starwarisbetter.lan,DNS:ftp.starwarisbetter.lan"
chmod 600 /etc/ssl/starwarisbetter/*
```

Conf ProFTPD :
```bash
mv /etc/proftpd/proftpd.conf /etc/proftpd/proftpd.conf.backup
nano /etc/proftpd/proftpd.conf
```

`/etc/proftpd/proftpd.conf` :
```conf
ServerName                  "ProFTPD Starfleet"
DefaultRoot                 /var/www
RequireValidShell           off

# Auth LDAP (activée plus tard)
AuthOrder                   mod_ldap.c mod_auth_unix.c

# TLS
<IfModule mod_tls.c>
  TLSEngine                 on
  TLSLog                    /var/log/proftpd/tls.log
  TLSProtocol               TLSv1.2 TLSv1.3
  TLSRSACertificateFile     /etc/ssl/starwarisbetter/starwarisbetter.crt
  TLSRSACertificateKeyFile  /etc/ssl/starwarisbetter/starwarisbetter.key
  TLSOptions                NoCertRequest
  TLSRequired               on
</IfModule>

# Passive mode
PassivePorts                40000 40100
```

Démarrage :
```bash
systemctl enable proftpd
systemctl restart proftpd
systemctl status proftpd
```

---

## Nginx + PHP (multi-FPM)

Paquets PHP (exemples) :
```bash
apt install -y php8.2-fpm php8.2-cli php8.2-mysql php8.2-xml php8.2-mbstring
apt install -y php7.4-fpm php7.4-cli php7.4-mysql php7.4-xml php7.4-mbstring
```

Vérification services :
```bash
systemctl status php8.2-fpm
systemctl status php7.4-fpm
```

Arborescence web :
```bash
mkdir -p /var/www/starwarisbetter/{www8,www7,phpmyadmin,admin}
chown -R www-data:www-data /var/www/starwarisbetter
chmod -R 755 /var/www/starwarisbetter
```

Répertoires Nginx :
```bash
mkdir -p /etc/nginx/sites-available /etc/nginx/sites-enabled
```

Inclure les vhosts : `/etc/nginx/nginx.conf`
```nginx
http {
    # ... conf existante ...
    include /etc/nginx/sites-enabled/*;
}
```

Certificat SSL (si différent de celui FTP) :
```bash
mkdir -p /etc/ssl/starwarisbetter
openssl req -x509 -nodes -days 365 -newkey rsa:4096 \
  -keyout /etc/ssl/starwarisbetter/starwarisbetter.key \
  -out /etc/ssl/starwarisbetter/starwarisbetter.crt \
  -subj "/C=FR/ST=Paris/L=Paris/O=Starfleet/OU=IT/CN=starwarisbetter.lan"
```

Snippets FastCGI (si manquants) :
```bash
mkdir -p /etc/nginx/snippets
nano /etc/nginx/snippets/fastcgi-php.conf
```
```nginx
fastcgi_split_path_info ^(.+\.php)(/.+)$;
fastcgi_index index.php;
include fastcgi_params;
fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
fastcgi_param PATH_INFO $fastcgi_path_info;
```

### Vhosts

`/etc/nginx/sites-available/www8.conf` (PHP 8.2) :
```nginx
server {
    listen 443 ssl;
    server_name www8.starwarisbetter.lan;

    ssl_certificate     /etc/ssl/starwarisbetter/starwarisbetter.crt;
    ssl_certificate_key /etc/ssl/starwarisbetter/starwarisbetter.key;

    root /var/www/starwarisbetter/www8;
    index index.php index.html index.htm;

    location / { try_files $uri $uri/ =404; }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php8.2-fpm.sock;
    }
}
```

`/etc/nginx/sites-available/www7.conf` (PHP 7.4) :
```nginx
server {
    listen 443 ssl;
    server_name www7.starwarisbetter.lan;

    ssl_certificate     /etc/ssl/starwarisbetter/starwarisbetter.crt;
    ssl_certificate_key /etc/ssl/starwarisbetter/starwarisbetter.key;

    root /var/www/starwarisbetter/www7;
    index index.php index.html index.htm;

    location / { try_files $uri $uri/ =404; }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php7.4-fpm.sock;
    }
}
```

`/etc/nginx/sites-available/phpmyadmin.conf` (PHP 8.2) :
```nginx
server {
    listen 443 ssl;
    server_name php.starwarisbetter.lan;

    ssl_certificate     /etc/ssl/starwarisbetter/starwarisbetter.crt;
    ssl_certificate_key /etc/ssl/starwarisbetter/starwarisbetter.key;

    root /var/www/starwarisbetter/phpmyadmin;
    index index.php;

    location / { try_files $uri $uri/ =404; }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php8.2-fpm.sock;
    }
}
```

`/etc/nginx/sites-available/admin.conf` (PHP 8.2) :
```nginx
server {
    listen 443 ssl;
    server_name admin.starwarisbetter.lan;

    ssl_certificate     /etc/ssl/starwarisbetter/starwarisbetter.crt;
    ssl_certificate_key /etc/ssl/starwarisbetter/starwarisbetter.key;

    root /var/www/starwarisbetter/admin;
    index index.php index.html;

    location / { try_files $uri $uri/ =404; }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php8.2-fpm.sock;
    }
}
```

Activer, tester, recharger :
```bash
ln -s /etc/nginx/sites-available/www8.conf       /etc/nginx/sites-enabled/
ln -s /etc/nginx/sites-available/www7.conf       /etc/nginx/sites-enabled/
ln -s /etc/nginx/sites-available/phpmyadmin.conf /etc/nginx/sites-enabled/
ln -s /etc/nginx/sites-available/admin.conf      /etc/nginx/sites-enabled/

nginx -t
systemctl reload nginx
```

---

## MariaDB

Installation & sécurisation :
```bash
apt install -y mariadb-server mariadb-client
mysql_secure_installation
```

Choix recommandés :
- Définir un **mot de passe root**  
- Supprimer **utilisateurs anonymes**  
- Supprimer **DB de test**  
- **Interdire** l’accès root **à distance**

Vérifier :
```bash
systemctl status mariadb
```

---

## LDAP + phpLDAPadmin

Configurer le suffixe : `dc=starwarisbetter,dc=lan` (exemple)

```bash
dpkg-reconfigure slapd
apt install -y phpldapadmin
apt install -y libnss-ldapd libpam-ldapd nslcd
```

### phpLDAPadmin — config minimale
`/etc/phpldapadmin/config.php` (adapter les DN/mots de passe) :
```php
<?php
$servers = new \PCA\Server();
$servers->setValue('server','name','LDAP Server');
$servers->setValue('server','host','127.0.0.1');
$servers->setValue('server','port',389);
$servers->setValue('server','base',array("dc=starwarisbetter,dc=lan"));
$servers->setValue('login','bind_id','cn=admin,dc=starwarisbetter,dc=lan');
$servers->setValue('login','bind_pass','MotDePasseAdmin');
$servers->setValue('server','tls',false);
$servers->setValue('appearance','hide_template_warning',true);
$servers->setValue('appearance','show_create_user_button',true);
```

### Base LDAP — unités d’organisation
`base.ldif` :
```ldif
dn: ou=people,dc=starwarisbetter,dc=lan
objectClass: organizationalUnit
ou: people

dn: ou=groups,dc=starwarisbetter,dc=lan
objectClass: organizationalUnit
ou: groups

dn: ou=admin,dc=starwarisbetter,dc=lan
objectClass: organizationalUnit
ou: admin
```

### Exemple utilisateur
`user.ldif` (adapter le suffixe) :
```ldif
dn: uid=shewbaca,ou=people,dc=starwarisbetter,dc=lan
objectClass: inetOrgPerson
objectClass: posixAccount
objectClass: shadowAccount
cn: Shewbaca
sn: User
uid: shewbaca
uidNumber: 10000
gidNumber: 10000
homeDirectory: /home/shewbaca
loginShell: /bin/bash
userPassword: {SHA}n2Qq1vJ3F3G0+H8g3s9b1fXk2X0=
```

Générer un mot de passe SHA :
```bash
slappasswd -h {SHA} -s "captainkirkisweak"
```

---

## Fichiers de configuration suivis

```
/etc/apt/sources.list
/etc/default/isc-dhcp-server
/etc/dhcp/dhcpd.conf
/etc/dhcp/dhcpd.conf.backup
/etc/bind/named.conf.options.backup
/etc/bind/named.conf.options
/etc/bind/named.conf.local.backup
/etc/bind/named.conf.local
/etc/bind/db.local
/etc/bind/db.starwarisbetter.lan
/etc/proftpd/proftpd.conf
/etc/proftpd/proftpd.conf.backup
/etc/nginx/nginx.conf
/etc/nginx/snippets/fastcgi-php.conf
/etc/nginx/sites-available/{www8.conf,www7.conf,phpmyadmin.conf,admin.conf}
/etc/nginx/sites-enabled/* (liens)
/var/www/starwarisbetter/{www8,www7,phpmyadmin,admin}
/etc/ssl/starwarisbetter/*
/etc/phpldapadmin/config.php
```

---

## Sécurisation & pare-feu

> Exemple avec **UFW** (HTTP/HTTPS, DNS, DHCP, FTP passif) :

```bash
# Par défaut
ufw default deny incoming
ufw default allow outgoing

# SSH (si nécessaire)
ufw allow 22/tcp

# Web
ufw allow 80/tcp
ufw allow 443/tcp

# DNS
ufw allow 53/tcp
ufw allow 53/udp

# DHCP (serveur)
ufw allow 67/udp
ufw allow 68/udp

# FTP + passif
ufw allow 21/tcp
ufw allow 40000:40100/tcp

# LDAP (selon besoin)
ufw allow 389/tcp

# Activer et vérifier
ufw enable
ufw status verbose
```

---

## Notes & points d’attention

- **Cohérence de domaine** : utilise **`starwarisbetter.lan`** partout (DNS, LDAP, vhosts, certificats).  
- **Noms d’interfaces** : `ens33`, `ens37`, `enp2s5` varient selon l’hyperviseur → vérifier avec `ip a`.  
- **Versions PHP** : tu mixes **8.3**, **8.2**, **7.4**. Garde uniquement celles nécessaires et aligne les `fastcgi_pass` sur les *sockets* correspondantes.  
- **Citations typographiques** : remplace les guillemets courbes `« »`/`”` par des **"** dans fichiers de conf.  
- **Certificats** : unifier l’emplacement et le **CN/SAN** avec le domaine interne.  
- **BIND** : incrémente le **Serial** à chaque modification de zone.  
- **Sécurité** : DNS en récursif seulement pour le LAN, UFW restrictif, MariaDB durci, TLS ≥ 1.2.  
- **Polkit** : la règle accorde des droits ciblés au groupe `starfleet-admin` → vérifier qu’aucune commande non souhaitée n’est permise.

---

_Besoin d’un export supplémentaire (PDF, DOCX, README structuré par rôles) ? Dis-moi le format exact._
