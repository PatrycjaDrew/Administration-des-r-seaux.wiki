---

**Auteurs :** De Henau Dudley, Drewnowska Patrycja, Detilleux Bruno

**Date de rédaction :** 24/11/2024

---

# Description Labo

Dans ce laboratoire, nous verrons les procédures de déploiement d'un serveur de monitoring basé sur LibreNMS. 

# Prérequis

Pour ce laboratoire. Le labo 2 avec les deux machines serveurs doivent être terminé et fonctionnel. Sans ça, nous n'aurons rien a monitoré.

<details>
<summary><h1> Déploiement LibreNMS </h1></summary>
   <details>
   <summary><h2> Installation et configuration de notre machine Debian </h2></summary>

   Pour la procédure de création de la VM sur notre proxmox, le tutoriel se trouve ici : [Procédure création VM proxmox] 
   (https://github.com/PatrycjaDrew/Administration-des-r-seaux/wiki/Creation-d'une-VM-sur-Proxmox)

   Pour ce qui est de la configuration de notre machine Debian, vous pouvez vous rendre ici : [Configuration Debian] 
   (https://github.com/PatrycjaDrew/Administration-des-r-seaux/wiki/Configuration-d'une-machine-linux-sur-proxmox)

   </details>

   <details>
   <summary><h2> Réglages par défauts </h2></summary>

      <details>
      <summary><h3> Repo Debian </h3></summary>

      Dans un premier temps, il faut vérifier su les repos debian sont installé correctement. Si non, suivre le troubleshouting [décrit ici] 
      (https://github.com/PatrycjaDrew/Administration-des-r-seaux/wiki/Labo-1#troubleshooting-d%C3%A9p%C3%B4ts-debian-)

      </details>

      <details>
      <summary><h3> Réglage TimeZone </h3></summary>

      Dans les futures étapes, nous allons devoir installé PHP. PHP utilise les réglages de notre système pour régler le fuseaux horraire. Pour éviter 
      de devoir les réglers manuellement plus tard. Nous allons directement régler la bonne timezone. 

      Pour cela, nous allons utiliser la commande suivante : ```timedatectl set-timezone Europe/Brussels```

      ![3](https://github.com/user-attachments/assets/03c20df3-f9c5-42f2-b394-489082d1719f)

      </details>

   </details>

   <details>
   <summary><h2> Installation des dépendances requises </h2></summary>

   Dans un premier temps, nous allons mettre à jour les paquets installé sur notre machine. Pour cela, nous lancons la commande ```apt update && apt 
   upgrade -y```

   ![4](https://github.com/user-attachments/assets/4e15581e-2b01-4368-a71b-5ec996c53614)

   Nous allons ensuite installer les paquets nécessaire au bon fonctionnement de libreNMS avec la commande <code>apt install acl apt-transport-https ca- 
certificates curl fping git graphviz imagemagick lsb-release mariadb-client mariadb-server mtr-tiny nginx-full nmap php-cli php-curl php-fpm php-gd 
php-gmp php-mbstring php-mysql php-snmp php-xml php-zip python3-dotenv python3-pip python3-pymysql python3-redis python3-setuptools python3-systemd 
rrdtool snmp snmpd unzip wget whois -y
</code>

   
   ![5](https://github.com/user-attachments/assets/667e0dc6-4cb5-4265-9226-331ee1776e80)

   </details>

   <details>
   <summary><h2> Installation de LibreNMS </h2></summary>

   Nous allons ici télécharger LibreNMS. Pour cela, nous allons cloner le github de LibreNMS. Nous allons stocker ça dans le dossier OPT à la racine. 
   
   ```cd /opt```
   ```git clone https://github.com/librenms/librenms.git```

   ![6](https://github.com/user-attachments/assets/0989ad5d-fe63-4892-bc4f-735a4de51ccc)

   </details>

   <details>
   <summary><h2> User dédié LibreNMS et permissions</h2></summary>

   Pour des questions de sécurité et de praticité. Tous les users ne devrait pas avoir accès à LibreNMS. Aussi, ce n'est pas un userroot qui devrait tourner le programme. Nous allons donc dréer un user dédié. Nous allos créer LibreNMS et lui donner un acces total au dossier LibreNMS. 

   <code>useradd librenms -d /opt/librenms -M -r -s "$(which bash)"</code>

   ![7](https://github.com/user-attachments/assets/ce933407-7197-46f4-9fcc-ce5c1f31cb49) 

   Et nous lui donnons la propriété et les droits sur l'entièrté du dossier : 

   <code>chown -R librenms:librenms /opt/librenms
chmod 771 /opt/librenms
setfacl -d -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/
setfacl -R -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/
</code>

   </details>

   <details>
   <summary><h2>Réglages Dépendance</h2></summary>
   Ici, nous allons régler toutes nos dépendances nécessaire au bon fonctionnement de libreNMS. 

      <details>
      <summary><h3> MariaDB </h3></summary>

      Nous allons créer les différents user et table nécessaire à LibreNMS. 

      Tout d'

      </details>
   
   </details>

</details>

<details>
<summary><h1> Sources </h1></summary>
Pour la réalisation de notre laboratoires, voici les sources qui nous ont été utiles. 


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

# Synthèse des concepts liés SNMP : [Voir ici](https://github.com/PatrycjaDrew/Administration-des-r-seaux/wiki/Synth%C3%A8se-de-certains-concepts-SNMP)