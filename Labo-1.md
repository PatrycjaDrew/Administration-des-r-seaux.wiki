---

**Date :** 17 octobre 2024

**Auteurs :** De Henau Dudley, Drewnowska Patrycja, Detilleux Bruno

**Date de rédaction :** 25/10/2024

---
Pour résumer on a : 
    Le serveur du prof --> hyperviseur03 Proxmox --> hyperviseur Proxmox créer par nous --> dans ce Proxmox on installe des VMs et notre infra réseau (qui contient aussi un Jump pour pouvoir avoir accès à Proxmox et qui sera remplacé par notre Firewall pfSense à terme).

# Procédures du Labo : 

## Installation et connexion à notre premier Proxmox : 
1) Allez sur le Site Web `https://hyp-03.lssystem.be`
2) Authentifiez vous avec le user et le mot de passe fournit : 
   - User : `stuGID` 
      > Ex: stu34
   - Mot de passe : `Test1234`
      > Faites attention de choisir le **Realm** `Proxmox VE authentication server`

***screenshot*** *(Ecran de connexion)*

3) Changez le mot de passe en allant sur l'onglet en haut à droite `stu34@pve` --> `Mot de passe`.
4) Puis allez sur `4341 (hyp-stu-341)`, cliquez sur l'onglet `console` et cliquez sur `Start now`
5) Là on lance l'installation de Proxmox en mode GUI : 
   - Faites attention à choisir le disque de `8Go`
   - Mettez l'adresse IP de l'hyperviseur 
      > Ex: `172.16.0.34/24`
   - Mettez la passerelle par défaut 
      > Ex: `172.16.0.1`
   - Le DNS est `1.1.1.1`
   - Le FQDN est `hyp-stu-GID.ephec.lab`
   - Choisissez l'interface connectée au bridge `lan` (on peut la trouver dans l'onglet `hardware`)
   - Ignorez l'avertissement d'espace faible

***screenshot*** *(Détailler l'installation de Proxmox)*

6) Connectez vous à distance (en RDP via l'application `Bureau à distance` de Windows) sur une machine dans le LAN du Labo (donc sur le réseau de l'école) avec l'adresse IP fournie dans le PDF :
   > Ex: `193.190.65.82:33893`

7) Connectez vous au Proxmox qu'on vient d'installer : 
   - Allez sur Firefox et entrez l'adresse IP de votre Hyperviseur Proxmox que vous avez définit lors de l'installation
      > `172.16.0.34:8006` dans notre cas avec le port par défaut qui est `8006`
   - Ensuite connectez vous avec les identifiants et mot de passe que vous avez définit lors de l'installation et prenez le **Realm** `Linux PAM standard authentication`

***screenshot*** *(notre écran de connexion)*

---

## Création de nos 2 Linux Bridge : 
1) **Pour créer 2 `Linux Bridge`** : 
   - On clique sur notre Hypeviseur 
      > Ex: `hyp-stu-341`
   - On va dans l'onglet `Network` et on clique sur `Create`--> `Linux Bridge`
   - On peut tout laisser par défaut ou définir nous même l'adresse IP de l'Hyperviseur dans ce *Réseau Virtuel* et choisir le port du Réseau 
      > Ex: vmbr0
   - On clique ensuite sur `Apply Configuration`

---

## Création de notre volume ZFS : 

1) **Pour créer un volume `ZFS` en `RAID 1`** : 
   - *(Détailler comment on a fait)*
   - 

---

## Création de nos 3 VMs : 

### Créer des `VMs` dans notre Proxmox : 
1) **Configuration des VMs avant démarrage** : 
   - Cliquez sur le bouton `Create VM` en haut à droite : 
   - Dans la première fenêtre on peut tout laisser par défaut (excepté le *Nom* et le *VM Id* où vous pouvez mettre ce que vous voulez afin de vous y retrouver)
   - Dans la deuxième fenêtre dans le champs `Image ISO` choisissez l'image que vous avez installé au point 9
   - Dans la troisième fenêtre `Système` laissez tout par défaut
   - Dans la quatrième fenêtre choisissez une taille de disque appropriée à allouer à votre VM (Nous avons décidez d'allouer 2.5Gb dans notre cas)
   - Dans la cinquième et la sixième fenêtre laissez tout par défaut (fenêtre `Processeur` et `Mémoire`)
   - Dans la septième fenêtre `Réseau` choisissez le port du réseau auquel vous voulez la connecter (ex: `vmbr1` pour la VM1)
   - Ensuite confirmer à la dernière fenêtre la config

2) **Installation de Debian sur nos VMs** : 
   - Cliquer sur votre VM créée et aller dans l'onglet `Console` --> `Start now` : 
   - Ensuite commencez l'installation en suivant la procédure (choisissez les paramètres que vous voulez pour la VM)
   - Lorsqu'elle est installée démarrez là et connecté vous avec vos identifiants
   - Ensuite mettez les configs que vous voulez

### Spécificité de notre VM3 Routeur : 
 
Notre VM3, qui est le `Routeur/Switch` de notre petite infrastructure réseau, est connectée aux 3 `Linux Bridge` créé.

Par défaut nos VMs n'ont qu'une carte réseau, pour pouvoir la connecter à plusieurs réseau il faut alors ajouter des cartes réseaux.

Pour se faire nous avons fait comme ceci : 
   - Cliquez sur la VM
   - Allez dans l'onglet `Matériel`
   - Cliquez sur le menu `Ajouter` --> `Carte Réseau`
   - Choisir le `Port` et cliquer sur `Ajouter`
   - Ensuite allez dans votre VM dans le fichier de Config `/etc/network/interfaces`
   - Prenez exemple sur notre fichier de config suivant où nous avons 3 cartes réseaux et donc 3 réseaux auquel notre VM est connectée. 
      - On attribue une adresse IP dans chacun des réseaux
      - On mentionne les "dns-nameservers"
      - On mentionne aussi un nom de domaine

***screenshot*** *(fichier de config d'interfaces de la VM3)*

   - Ensuite on redémarre le service réseau de la VM pour que nos modifications s'appliquent : 

      ```systemctl restart network```
   - Et puis on peut vérifier que notre VM à bien les 3 cartes réseaux **UP** en faisant `ip a` ou bien `ip link show`.
   - Et pour finir on teste les connectivités en faisant des `pings` 
      > Ex: `ping 192.168.1.10`, ma VM3 ping alors ma VM1

---

## Mise en place du Routage et de la NAT : 

### Activer et configurer le Routage et la NAT sur la VM3 : 
   - **Routage** : 
      - Allez dans la VM3 qui fait office de Routeur
      - Allez dans la console et allez dans le fichier de configuration `/etc/sysctl.conf` 
         > Commande: `nano /etc/sysctl.conf`
      - Ajoutez ou décommentez la ligne de configuration suivante et enregistrez le fichier avant de quitter : 

         ```net.ipv4.ip_forward=1```

      - Ensuite redémarrez la VM ou bien taper la commande suivante en console : 

         ```sysctl -w net.ipv4.ip_forward=1```

   - **NAT**: 
      - Mettez à jour tous les paquets sur le Debian de la VM en faisant ceci : 
         
         ``` apt update ```
         
         > NB : si cela ne fonctionne pas et que vous obtenez une erreur suivez la section [*Troubleshooting Dépôts Debian*](https://github.com/PatrycjaDrew/Administration-des-r-seaux/wiki/Labo-1/_edit#troubleshooting-d%C3%A9p%C3%B4ts-debian-) : 
            
      - Installez les paquets `iptables` :

         ```apt install iptables```

      - Ensuite tapez les commandes suivantes afin de laisser passer les requêtes des 2 réseaux vers internet : 

         ```
         iptables -t nat -A POSTROUTING -o ens18 -j MASQUERADE
         iptables -A FORWARD -i ens19 -o ens20 -j ACCEPT
         iptables -A FORWARD -i ens20 -o ens19 -j ACCEPT
         ```

      - Ensuite on enregistre les règles qu'on a établis pour qu'elles persistent après un redémarrage : 

         ```
         apt install iptables-persistent
         netfilter-persistent save
         ```

## Troubleshooting Dépôts Debian : 
1) Allez dans le fichier `/etc/apt/sources.list` et commentez les lignes qui commencent par un `#` 
> Exemple: `# cdrom:[Debian GNU/Linux 12.7.0 _Bookworm_ - Official amd64 NETINST...]`
2) Ensuite ajoutez les dépôts en ligne de Debian : 

   ```
   deb http://deb.debian.org/debian/ bookworm main contrib non-free
   deb http://deb.debian.org/debian/ bookworm-updates main contrib non-free
   deb http://security.debian.org/debian-security bookworm-security main contrib non-free
   ```

3) Enregistrez le fichier (`Ctrl+X`), quittez le et réessayez la commande `apt update`