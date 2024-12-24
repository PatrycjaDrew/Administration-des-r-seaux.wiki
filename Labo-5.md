

---

**Auteurs :** De Henau Dudley, Drewnowska Patrycja, Detilleux Bruno  

**Date de rédaction :** 24/12/2024  

---  

# Prélude  

Ce labo a été réalisé deux fois : une fois par l'installation manuelle sur la machine, et l'autre par l'utilisation de Docker.  
Notre laboratoire est, dans sa finalité, réalisé avec Docker. Cependant, le laboratoire alternatif est présent sous [ce WIKI](https://github.com/PatrycjaDrew/Administration-des-r-seaux/wiki/Labo-5-Alternatif).  

Nous sommes revenus à un état antérieur à cause d'un bug survenu, non loin de l'analyse de la trace Wireshark, qui a corrompu l'entièreté de notre machine. Nous ne savions pas pourquoi, mais nous n'étions pas occupés dessus à ce moment-là.  
Nous avons donc refait le déploiement, mais avons opté pour la deuxième solution, histoire de ne pas répéter deux fois bêtement la même configuration.  

# Description Labo  

Dans ce laboratoire, nous déployons une solution de monitoring LibreNMS à l'aide de Docker.  

# Prérequis  

Il suffit d'avoir une machine à monitorer.  

# Procédure  

<details>  
<summary><h2> Création et installation de notre machine Debian </h2></summary>  

Pour la création de notre VM, référez-vous à ce wiki : [Creation VM](https://github.com/PatrycjaDrew/Administration-des-r-seaux/wiki/Creation-d'une-VM-sur-Proxmox)  

Pour ce qui est de l'installation de Debian, référez-vous à ce wiki : [Installation Debian](https://github.com/PatrycjaDrew/Administration-des-r-seaux/wiki/Configuration-d'une-machine-linux-sur-proxmox)  

</details>  

<details>  
<summary><h2> Installation des prérequis </h2></summary>  

Pour les prérequis, il vous suffit d'installer Docker. Pour ce faire, nous allons dans un premier temps ajouter les dépôts officiels :  

```  
apt-get update  
apt-get install ca-certificates curl  
install -m 0755 -d /etc/apt/keyrings  
curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc  
chmod a+r /etc/apt/keyrings/docker.asc  
echo \  
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian \  
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \  
  tee /etc/apt/sources.list.d/docker.list > /dev/null  
apt-get update  
```  

Une fois cela fait, nous pouvons installer Docker et tout ce qu'il nous faut pour l'exécution de Docker :  
`apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y`  

Nous pouvons vérifier si l'installation a correctement fonctionné en exécutant ceci :  
`docker run hello-world`  

![image](https://github.com/user-attachments/assets/9fc1b125-31d0-4b69-9dfe-88c86bc50ef6)  

</details>  

<details>  
<summary><h2> Écriture et déploiement de notre Docker Compose </h2></summary>  

Pour le déploiement des applications nécessaires, nous avons créé un Docker Compose où toutes les dépendances logicielles de LibreNMS seraient gérées. Ainsi, le déploiement se fait rapidement et sans encombre.  

Dans un premier temps, nous allons nous rendre dans `/opt` et faire ceci :  

```  
mkdir librenms  
cd librenms  
wget https://github.com/librenms/docker/archive/refs/heads/master.zip  
unzip master.zip  
cd docker-master/examples/compose  
```  

Cela va créer un dossier où sera téléchargé le fichier `master.zip` contenant des exemples de déploiement de LibreNMS, les Dockerfiles officiels, etc.  
Nous allons nous concentrer sur les documents dans `/opt/librenms/docker-master/examples/compose`.  

Ici, vous aurez un fichier qui s'appelle `compose.yml`. Renommez-le avec :  
```mv compose.yml backupexample```  
Puis créez un fichier en exécutant :  
```nano docker-compose.yml```  

![image](https://github.com/user-attachments/assets/a8c6fdc7-8f5e-47b3-b3e6-c223bb6eb7e9)  

Dans votre Docker Compose, collez cette configuration :  

```
version: "3.8"
 
services:
  db:
    image: mariadb:10
    container_name: librenms_db
    command:
      - "mysqld"
      - "--innodb-file-per-table=1"
      - "--lower-case-table-names=0"
      - "--character-set-server=utf8mb4"
      - "--collation-server=utf8mb4_unicode_ci"
    volumes:
      - "./db:/var/lib/mysql"
    environment:
      - TZ=Europe/Paris
      - MYSQL_ROOT_PASSWORD=supersecurepassword
      - MYSQL_DATABASE=librenms
      - MYSQL_USER=librenms
      - MYSQL_PASSWORD=librenms_password
    restart: always
 
  redis:
    image: redis:7.2-alpine
    container_name: librenms_redis
    environment:
      - TZ=Europe/Paris
    restart: always
 
  msmtpd:
    image: crazymax/msmtpd:latest
    container_name: librenms_msmtpd
    environment:
      - MSMTP_HOST=smtp.example.com
      - MSMTP_PORT=587
      - MSMTP_USER=user@example.com
      - MSMTP_PASSWORD=supersecurepassword
      - MSMTP_TLS=on
    restart: always
 
  librenms:
    image: librenms/librenms:latest
    container_name: librenms
    hostname: librenms
    cap_add:
      - NET_ADMIN
      - NET_RAW
    ports:
      - "8000:8000"
    depends_on:
      - db
      - redis
      - msmtpd
    volumes:
      - "./librenms:/data"
    environment:
      - TZ=Europe/Paris
      - PUID=1000
      - PGID=1000
      - DB_HOST=db
      - DB_NAME=librenms
      - DB_USER=librenms
      - DB_PASSWORD=librenms_password
      - DB_TIMEOUT=60
    restart: always
 
  dispatcher:
    image: librenms/librenms:latest
    container_name: librenms_dispatcher
    hostname: librenms-dispatcher
    cap_add:
      - NET_ADMIN
      - NET_RAW
    depends_on:
      - librenms
      - redis
    volumes:
      - "./librenms:/data"
    environment:
      - TZ=Europe/Paris
      - PUID=1000
      - PGID=1000
      - DB_HOST=db
      - DB_NAME=librenms
      - DB_USER=librenms
      - DB_PASSWORD=librenms_password
      - DB_TIMEOUT=60
      - REDIS_HOST=redis
      - DISPATCHER_NODE_ID=dispatcher1
      - SIDECAR_DISPATCHER=1
    restart: always
 
  syslogng:
    image: librenms/librenms:latest
    container_name: librenms_syslogng
    hostname: librenms-syslogng
    cap_add:
      - NET_ADMIN
      - NET_RAW
    depends_on:
      - librenms
      - redis
    ports:
      - "514:514/tcp"
      - "514:514/udp"
    volumes:
      - "./librenms:/data"
    environment:
      - TZ=Europe/Paris
      - PUID=1000
      - PGID=1000
      - DB_HOST=db
      - DB_NAME=librenms
      - DB_USER=librenms
      - DB_PASSWORD=librenms_password
      - DB_TIMEOUT=60
      - SIDECAR_SYSLOGNG=1
    restart: always
 
  snmptrapd:
    image: librenms/librenms:latest
    container_name: librenms_snmptrapd
    hostname: librenms-snmptrapd
    cap_add:
      - NET_ADMIN
      - NET_RAW
    depends_on:
      - librenms
      - redis
    ports:
      - "162:162/tcp"
      - "162:162/udp"
    volumes:
      - "./librenms:/data"
    environment:
      - TZ=Europe/Paris
      - PUID=1000
      - PGID=1000
      - DB_HOST=db
      - DB_NAME=librenms
      - DB_USER=librenms
      - DB_PASSWORD=librenms_password
      - DB_TIMEOUT=60
      - SIDECAR_SNMPTRAPD=1
    restart: always
```

A ce fichier, pensez à bien changer les mots de passe par défaut.  

*Note : Le fuseau horaire est configuré sur Paris. Cela ne change rien, mais c'est un choix que j'ai toujours préféré plutôt que de mettre la ville où j'habite :)*  

Pour lancer notre docker compose, il suffira de faire ceci : ```docker compose up -d```  

![image](https://github.com/user-attachments/assets/7aca7386-1a38-4e5f-9a7c-629cc2fbabce)  

Et enfin, l'installation se lancera. Une fois tous les conteneurs téléchargés et démarrés, vous pourrez dès à présent vous rendre sur la page web à l'adresse suivante : http://adressedevotreserveurlibrenms/8000.  

</details>  
<details>  
<summary><h2> Installation SNMP sur machine monitorée </h2></summary>  

Nous devons aussi installer le programme permettant de récupérer les métriques de nos hyperviseurs. Nous nous rendons donc sur nos hyperviseurs et exécutons la commande suivante : ```apt install snmpd```  
Cela aura pour effet d'installer SNMP.  

Pour configurer SNMP sur notre machine pour qu'il écoute sur le bon port, nous allons modifier le fichier suivant : ```/etc/snmp/snmpd.conf```  

Sur la ligne ```agentAddress```, assurez-vous d'avoir ```udp:161```  

![24](https://github.com/user-attachments/assets/bbe61ea3-05f4-45e7-a73c-d8205377151b)  

Redémarrez ensuite SNMP en exécutant ```systemctl restart snmpd```  

Votre machine est enfin prête à être monitorée.  

</details>  

<details>  
<summary><h2> Configuration Web et ajout de machine </h2></summary>  

Maintenant qu'on a accès à notre page web de monitoring, il ne reste plus qu'à la configurer.  

Dans un premier temps, nous arrivons sur une page nous demandant de créer notre utilisateur admin. Les 3 champs sont obligatoires.  

![100](https://github.com/user-attachments/assets/db16494e-e9cd-4fb8-81fb-438d2f49c4e9)  

Une fois fait, il nous indique que tout est bon. Nous pouvons cliquer sur le V.  

![101](https://github.com/user-attachments/assets/cfc10caa-d5c3-4a8d-baaf-0a17e05aba34)  

Une dernière page apparaît, nous permettant de choisir des réglages graphiques et de finaliser l'installation. Nous allons simplement terminer.  

![102](https://github.com/user-attachments/assets/c2144f10-559e-4852-a8ea-4078f6b287c9)  

Il nous propose maintenant de nous connecter.  

![103](https://github.com/user-attachments/assets/13982de1-d5dd-429a-8871-7452037168df)  

Et nous voilà sur la page de validation.  

![image](https://github.com/user-attachments/assets/4b20bd1d-d12d-448f-bd14-912a60eafd8d)  

Les erreurs existantes ne sont pas un problème.  

Nous pouvons ajouter un premier appareil.  

![23](https://github.com/user-attachments/assets/e3837fb8-e1e4-499d-8276-6d61c2ec8a34)  

Et entrer les coordonnées.  

![35](https://github.com/user-attachments/assets/fab8372f-2b62-43fa-b6b7-e733088706c3)  

Une fois nos machines ajoutées, nous pouvons maintenant constater qu'elles ont bien été ajoutées et sont correctement monitorées.

![36](https://github.com/user-attachments/assets/fe503bec-a210-4e37-8723-67ed97294ec3)

</details>  

---

<details>  
<summary><h1> Source </h1></summary>  

Voici les liens qui ont été utiles à ce labo :  

[Docker](https://docs.docker.com/engine/install/debian/)  
[LibreNMS Docker](https://docs.librenms.org/Installation/Docker/)  

</details>  
<details>  
<summary><h1> Synthèse SNMP </h1></summary>  

La synthèse sur les concepts SNMP et l'analyse Wireshark est disponible sur [ce WIKI](https://github.com/PatrycjaDrew/Administration-des-r-seaux/wiki/Synth%C3%A8se-de-certains-concepts-SNMP)  

</details>  

