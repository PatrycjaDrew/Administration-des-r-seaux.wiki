
---

**Auteurs :** De Henau Dudley, Drewnowska Patrycja, Detilleux Bruno

**Date de rédaction :** 24/11/2024

---

# Description Labo

Dans ce laboratoire, nous verrons les procédures de déploiement d'un serveur de monitoring basé sur LibreNMS. 

# Prérequis

Pour ce laboratoire, le labo 2 avec les deux machines serveurs doit être terminé et fonctionnel. Sans cela, nous n'aurons rien à monitorer.

<details>
<summary><h1> Déploiement LibreNMS </h1></summary>
   <details>
   <summary><h2> Installation et configuration de notre machine Debian </h2></summary>

   Pour la procédure de création de la VM sur notre Proxmox, le tutoriel se trouve ici : [Procédure création VM Proxmox] 
   (https://github.com/PatrycjaDrew/Administration-des-r-seaux/wiki/Creation-d'une-VM-sur-Proxmox)

   Pour ce qui est de la configuration de notre machine Debian, vous pouvez vous rendre ici : [Configuration Debian] 
   (https://github.com/PatrycjaDrew/Administration-des-r-seaux/wiki/Configuration-d'une-machine-linux-sur-proxmox)

   </details>

   <details>
   <summary><h2> Réglages par défaut </h2></summary>

      <details>
      <summary><h3> Repo Debian </h3></summary>

      Dans un premier temps, il faut vérifier si les repos Debian sont installés correctement. Sinon, suivre le troubleshooting [décrit ici] 
      (https://github.com/PatrycjaDrew/Administration-des-r-seaux/wiki/Labo-1#troubleshooting-d%C3%A9p%C3%B4ts-debian-)

      </details>

      <details>
      <summary><h3> Réglage TimeZone </h3></summary>

      Dans les futures étapes, nous allons devoir installer PHP. PHP utilise les réglages de notre système pour régler le fuseau horaire. Pour éviter 
      de devoir les régler manuellement plus tard, nous allons directement régler la bonne timezone. 

      Pour cela, nous allons utiliser la commande suivante : ```timedatectl set-timezone Europe/Brussels```

      ![3](https://github.com/user-attachments/assets/03c20df3-f9c5-42f2-b394-489082d1719f)

      </details>

   </details>

   <details>
   <summary><h2> Installation des dépendances requises </h2></summary>

   Dans un premier temps, nous allons mettre à jour les paquets installés sur notre machine. Pour cela, nous lançons la commande ```apt update && apt 
   upgrade -y```

   ![4](https://github.com/user-attachments/assets/4e15581e-2b01-4368-a71b-5ec996c53614)

   Nous allons ensuite installer les paquets nécessaires au bon fonctionnement de LibreNMS avec la commande <code>apt install acl apt-transport-https ca- 
certificates curl fping git graphviz imagemagick lsb-release mariadb-client mariadb-server mtr-tiny nginx-full nmap php-cli php-curl php-fpm php-gd 
php-gmp php-mbstring php-mysql php-snmp php-xml php-zip python3-dotenv python3-pip python3-pymysql python3-redis python3-setuptools python3-systemd 
rrdtool snmp snmpd unzip wget whois -y
</code>

   
   ![5](https://github.com/user-attachments/assets/667e0dc6-4cb5-4265-9226-331ee1776e80)

   </details>

   <details>
   <summary><h2> Installation de LibreNMS </h2></summary>

   Nous allons ici télécharger LibreNMS. Pour cela, nous allons cloner le GitHub de LibreNMS. Nous allons stocker cela dans le dossier OPT à la racine. 
   
   ```cd /opt```
   ```git clone https://github.com/librenms/librenms.git```

   ![6](https://github.com/user-attachments/assets/0989ad5d-fe63-4892-bc4f-735a4de51ccc)

   </details>

   <details>
   <summary><h2> User dédié LibreNMS et permissions</h2></summary>

   Pour des questions de sécurité et de praticité, tous les utilisateurs ne devraient pas avoir accès à LibreNMS. Aussi, ce n'est pas un utilisateur root qui devrait faire tourner le programme. Nous allons donc créer un utilisateur dédié. Nous allons créer l'utilisateur LibreNMS et lui donner un accès total au dossier LibreNMS. 

   <code>useradd librenms -d /opt/librenms -M -r -s "$(which bash)"</code>

   ![7](https://github.com/user-attachments/assets/ce933407-7197-46f4-9fcc-ce5c1f31cb49) 

   Et nous lui donnons la propriété et les droits sur l'entièreté du dossier : 

   <code>chown -R librenms:librenms /opt/librenms
chmod 771 /opt/librenms
setfacl -d -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/
setfacl -R -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/
</code>

   </details>
   <details>
   <summary><h2>MariaDB</h2></summary>

   Nous allons créer les différents utilisateurs et tables nécessaires à LibreNMS. 

   Tout d'abord, certains paramètres doivent être réglés pour être compatibles avec LibreNMS. 

   Nous nous rendons dans ```/etc/mysql/mariadb.conf.d/50-server.cnf``` et ajoutons les deux lignes suivantes : 

   ![8](https://github.com/user-attachments/assets/6232a877-903e-4927-8c4a-4c7c4ddeb69a)

   Nous pouvons ensuite lancer MariaDB et le configurer pour qu'il se lance au démarrage avec les commandes suivantes : 

   <code>systemctl enable mariadb</code>
   <code>systemctl start mariadb</code>

   ![9](https://github.com/user-attachments/assets/aa1dfa02-759a-4d6a-b1a9-e15338aa18a3)

   Nous allons pouvoir maintenant nous connecter à la base de données et créer les tables. 
   Pour nous connecter à la base de données, nous entrons ceci : 
   <code>mysql -u root</code>
     
   ![10](https://github.com/user-attachments/assets/c7a63147-1d27-43ba-9202-32db8f049be2)

   Et nous créons les utilisateurs au nom de notre utilisateur LibreNMS. 
   <code>
   CREATE DATABASE librenms CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   CREATE USER 'librenms'@'localhost' IDENTIFIED BY 'mdp';
   GRANT ALL PRIVILEGES ON librenms.* TO 'librenms'@'localhost';
   FLUSH PRIVILEGES;
   </code>

   Pensez à remplacer "mdp" par votre mot de passe.
      
   ![11](https://github.com/user-attachments/assets/c4767ded-5b30-4353-a840-b0f115c389e1)
</details>

<details>
   <summary><h2> PHP </h2></summary>

   Nous installons ici les dépendances PHP.

   <code>
   su - librenms
   ./scripts/composer_wrapper.php install --no-dev
   </code>

   Cela va lancer une installation importante : 

   ![12](https://github.com/user-attachments/assets/c2119123-b4f3-4131-a998-9d9f31df06b4)

</details>

<details>
   <summary><h3> PHP-FPM </h3></summary>

   Maintenant, il faut configurer PHP-FPM. Nous allons configurer PHP pour nos requêtes dirigeant vers LibreNMS. 

   Pour commencer, nous allons copier le fichier et le reconfigurer pour qu'il convienne à nos besoins. 

   <code>
   cp /etc/php/8.2/fpm/pool.d/www.conf /etc/php/8.2/fpm/pool.d/librenms.conf
   nano /etc/php/8.2/fpm/pool.d/librenms.conf</code>

   Et nous modifions les lignes suivantes pour utiliser le bon utilisateur et créer notre socket d'écoute.

   ![13](https://github.com/user-attachments/assets/639b9f76-bca8-458f-a714-04ebf1d6e479)

</details>

<details>
   <summary><h2> Nginx </h2></summary>

   Nous allons ensuite créer un fichier de configuration Nginx. 

   <code>nano /etc/nginx/sites-available/librenms.conf</code>

   Et y entrer la configuration suivante : 

   <code>
   server {
   listen      80;
   server_name librenms.example.com;
   root        /opt/librenms/html;
   index       index.php;
   charset utf-8;
   gzip on;
   gzip_types text/css application/javascript text/javascript application/x-javascript image/svg+xml text/plain text/xsd text/xsl text/xml image/x-icon;
   location / {
   try_files $uri $uri/ /index.php?$query_string;
   }
   location ~ [^/]\.php(/|$) {
    fastcgi_pass unix:/run/php-fpm-librenms.sock;
    fastcgi_split_path_info ^(.+\.php)(/.+)$;
    include fastcgi.conf;
   }
   location ~ /\.(?!well-known).* {
    deny all;
    }
   }
   </code>
      
   ![15](https://github.com/user-attachments/assets/031361e9-8fb6-4511-96c2-1089a98f65fd)

   Nous allons ensuite activer le site en créant un lien symbolique. 

   <code>ln -s /etc/nginx/sites-available/librenms.conf /etc/nginx/sites-enabled/librenms</code>

   et supprimer le lien symbolique de "default". 

   <code>rm /etc/nginx/sites-enabled/default</code>

   Nous pouvons ensuite redémarrer PHP-FPM et Nginx pour que notre nouvelle configuration soit prise en compte. 

   <code>
   systemctl reload nginx
   systemctl restart php8.2-fpm
   </code>
   
</details>
<summary><h2>SNMP</h2></summary>

Nous devons maintenant installer SNMP, ce qui nous permettra de récupérer les données à surveiller plus tard.

<code>cp /opt/librenms/snmpd.conf.example /etc/snmp/snmpd.conf
nano /etc/snmp/snmpd.conf</code>

Ici, nous allons modifier la valeur de `randomstringgoeshere`.

![image](https://github.com/user-attachments/assets/bf807927-4fd8-4421-bc76-6695d8ff79d2)

Et y mettre ce que nous voulons. Je vais noter `librenms`.

Ensuite, librenms a besoin de savoir dans quelle distribution nous nous trouvons. Nous allons exécuter ceci :

<code>curl -o /usr/bin/distro https://raw.githubusercontent.com/librenms/librenms-agent/master/snmp/distro
chmod +x /usr/bin/distro</code>

Nous pouvons ensuite redémarrer.

<code>systemctl enable snmpd
systemctl restart snmpd</code>

</details>

<details>
<summary><h1>Installation Web</h1></summary>

À présent, notre librenms est accessible à l'adresse suivante : <code>ipdevotremachine/install</code>

![17](https://github.com/user-attachments/assets/4e6d1825-51cc-4776-833f-a16c50dcc752)

Dans la fenêtre suivante, renseignez les informations de la base de données.

![18](https://github.com/user-attachments/assets/f05141bc-d652-4536-add2-b639c9e54405)

Nous pouvons ensuite construire notre base de données :

![19](https://github.com/user-attachments/assets/75c85100-c028-4c3f-a77a-eb754a344922)

Il nous demande ensuite de créer un utilisateur avec un mot de passe et un email. Une fois cela fait, vous pourrez passer à la suite.

![image](https://github.com/user-attachments/assets/2365dc9f-886e-4042-9aa2-8c29df084c41)

Nous pouvons alors finir l'installation.

![21](https://github.com/user-attachments/assets/8ad8c655-aaa3-406a-95a4-f425542c7c02)

</details>

<details>
<summary><h1>Ajout d'un appareil</h1></summary>

Une fois connecté, vous arriverez ici :

![22](https://github.com/user-attachments/assets/eb464c2b-8025-4cb0-a9bd-cdf9e0c44330)

Si des erreurs sont spécifiées plus bas, réglez-les comme librenms le propose.

Maintenant, nous allons nous rendre sur chaque hyperviseur et installer SNMP pour pouvoir récupérer les données surveillées.

Installez SNMP avec la commande <code>apt install snmpd</code>

Puis modifiez la ligne `agentaddress` dans le fichier `/etc/snmp/snmpd.conf` comme suit :

![image](https://github.com/user-attachments/assets/6b23c064-d588-4d95-8a5c-cb46de91516f)

Ensuite, redémarrez le service sur les deux machines avec la commande : <code>systemctl restart snmpd</code>

Nous pouvons ensuite ajouter les appareils. Rendez-vous d'abord ici :

![23](https://github.com/user-attachments/assets/6042cd38-ff7c-4983-a9cc-8ed4d5cb99a2)

Nous pouvons ensuite entrer les informations de nos deux proxmox.

![35](https://github.com/user-attachments/assets/9de816ad-32cd-44c6-a077-30e5f46eafb6)

Si tout fonctionne correctement, vous devriez maintenant pouvoir surveiller vos hyperviseurs.

![36](https://github.com/user-attachments/assets/c0faff53-134c-40cf-a2e5-643cd6d7e316)

</details>

</details>

<details>
<summary><h1>Sources</h1></summary>
Pour la réalisation de notre laboratoire, voici les sources qui nous ont été utiles.

https://shape.host/resources/efficient-network-monitoring-installing-librenms-on-debian-11

https://www.linode.com/docs/guides/installing-librenms/

https://www.howtoforge.com/how-to-install-librenms-monitoring-tool-on-debian-11/

https://www.howtoforge.com/how-to-install-librenms-on-debian-11/

https://www.youtube.com/watch?v=NYN1S73ST5M

https://www.tecmint.com/install-librenms-debian/

https://community.librenms.org/t/looking-for-instructions-to-upgrade-debian-11-bullseye-os-and-librenms-v22-9-0-3-to-current-stable-version/23590

https://docs.librenms.org/Support/Example-Hardware-Setup/

https://docs.librenms.org/Installation/Installation-Debian-10-Nginx/

https://docs.librenms.org/Installation/Install-LibreNMS/

</details>

# Synthèse des concepts liés à SNMP : [[Voir ici](https://github.com/PatrycjaDrew/Administration-des-r-seaux/wiki/Synth%C3%A8se-de-certains-concepts-SNMP)](https://github.com/PatrycjaDrew/Administration-des-r-seaux/wiki/Synth%C3%A8se-de-certains-concepts-SNMP)
