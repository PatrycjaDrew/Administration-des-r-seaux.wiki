---

**Date :** 17 octobre 2024

**Auteurs :** De Henau Dudley, Drewnowska Patrycja, Detilleux Bruno

---
Pour résumer on a : 
    Le serveur du prof --> hyperviseur03 Proxmox --> hyperviseur Proxmox créer par nous --> dans ce Proxmox on installe des VMs et notre infra réseau (qui contient aussi un Jump pour pouvoir avoir accès à Proxmox et qui sera remplacé par notre Firewall pfSense à terme).

Procédure : 
Aller sur le site 'https://hyp-03.lssystem.be/' et se connecter avec notre identifiant et notre mot de passe définis.
Aller sur la machine 'hyp-03' et cliquer sur la VM '4341 ...', la démarrer et installer Proxmox.
On choisit le disque de 8Go
On remplis les champs nécessaire tel que Password, country etc
Remplir les champs pour le réseau.

Après l'installation du Proxmox on va se connecter au Jump via une connexion RDP (Bureau à Distance de Windows) login (stu34) et mdp (premier mdp par défaut donner par le prof)
On va sur le navigateur web et on va sur notre machine installée (donc adresse ip de notre Proxmox qu'on vient d'installer et configurer)
Puis on se connecte avec user par défaut (root) et mdp définis lors de l'installation (Il faut selectionner le realm 'Linux' et ATTENTION au clavier en QWERTY).
Selectionner l'hyperviseur et créer 2 Linux bridges.
Ensuite on créer les disque ZFS.
Puis on télécharge une image Linux/Debian pour pouvoir créer nos VMs.

Ensuite on créer nos 3 VMs : 
    Pour chaque VM après leur création on précise le réseau.


## *Propre*

1) Allez sur le Site Web `https://hyp-03.lssystem.be`
2) S'authentifier avec le user et le mdp fournit (User : stuGID (ex: stu34) et Mdp : Test1234) en faisant attention de choisir le **Realm** `Proxmox VE authentication server`

***screenshot*** *(Ecran de connexion)*

3) Changez le mot de passe en allant sur l'onglet en haut à droite "stu34@pve" --> "Mot de passe".
4) Puis allez sur "4341 (hyp-stu-341)", cliquez sur l'onglet "console" et cliquez sur "Start now"
5) Là on lance l'installation de Proxmox en mode GUI : 
   - Faire attention à choisir le disque de `8Go`
   - Mettre l'adresse IP de l'hyperviseur (ex: `172.16.0.34/24`)
   - Mettre la passerelle `172.16.0.1`
   - Le DNS est `1.1.1.1`
   - Le FQDN est `hyp-stu-GID.ephec.lab`
   - Choisir l'interface connectée au bridge `lan` (on peut la trouver dans l'onglet "hardware")
   - Ignorer l'avertissement d'espace faible

***screenshot*** *(Détailler l'installation de Proxmox)*

6) Se connecter à distance (en RDP) sur une machine dans le LAN du Labo (donc sur le réseau de l'école) avec l'adresse suivante : `193.190.65.82:33893`
   - On se connecte en RDP (avec l'appli **Bureau à distance** de Windows) en entrant l'adresse IP mentionné à la ligne précédente.
7) Se connecter au Proxmox qu'on vient d'installer : 
   - On va sur Firefox et on entre l'adresse IP de notre Hyperviseur Proxmox qu'on a définis lors de l'installation (donc `172.16.0.34:8006` dans notre cas avec le port par défaut qui est `8006`)
   - Ensuite on se connecte avec les identifiants et mot de passe qu'on à définis lors de l'installation et on prends le **Realm** `Linux PAM standard authentication`

***screenshot*** *(notre écran de connexion)*

8) Ensuite on créer 2 `Linux Bridge`
   - On clique sur notre Hypeviseur (ex: hyp-stu-341)
   - On va dans l'onglet `Network` et on clique sur `Create`--> `Linux Bridge`
   - On peut tout laisser par défaut (ou définir nous même l'adresse IP de l'Hyperviseur dans ce *Réseau Virtuel* et choisir le port du Réseau (ex: vmbr0))
   - On clique ensuite sur `Apply Configuration`

9) Ensuite on créer un volume `ZFS` en `RAID 1` : 
   - *(Détailler comment on a fait)*
   - 

10) Ensuite on va créer des `VMs` dans notre Proxmox : 
   - Cliquer sur le bouton `Create VM` en haut à droite : 
      - Dans la première fenêtre on laisse peut tout laisser par défaut (excepté le *Nom* et le *VM Id* où vous pouvez mettre ce que vous voulez afin de vous y retrouver)
      - Dans la deuxième fenêtre dans le champs `Image ISO` choisissez l'image que vous avez installé au point 9
      - Dans la troisième fenêtre `Système` laissez tout par défaut
      - Dans la quatrième fenêtre choisissez une taille de disque appropriée à allouer à votre VM (Nous avons décidez d'allouer 2.5Gb dans notre cas)
      - Dans la cinquième et la sixième fenêtre laissez tout par défaut (fenêtre `Processeur` et `Mémoire`)
      - Dans la septième fenêtre `Réseau` choisissez le port du réseau auquel vous voulez la connecter (ex: `vmbr1` pour la VM1)
      - Ensuite confirmer à la dernière fenêtre la config
   - Cliquer sur votre VM créée et aller dans l'onglet `Console` --> `Start now` : 
      - Ensuite commencez l'installation en suivant la procédure (choisissez les paramètres que vous voulez pour la VM)
      - Lorsqu'elle est installée démarrez là et connecté vous avec vos identifiants
      - Ensuite mettez les configs que vous voulez

*NB : 
Pour la VM3 qui est le `Routeur/Switch` de notre petite infrastructure réseau celle-ci est connectée aux 3 `Linux Bridge` créé.
Par défaut nos VMs n'ont qu'une carte réseau, pour pouvoir la connecter à plusieurs réseau il faut ajouter des cartes réseau.
Pour se faire nous faisons comme ça : 
   - Cliquer sur la VM
   - Allez dans l'onglet `Matériel`
   - Cliquez sur le menu `Ajouter` --> `Carte Réseau`
   - Choisir le `Port` et cliquer sur `Ajouter`
   - Ensuite allez dans votre VM dans le fichier de Config `/etc/network/interfaces`
   - Prenez exemple sur notre fichier de config suivant où nous avons 3 carte réseau et donc 3 réseaux auquel notre VM est connectée. On attribue une adresse IP dans chacun des réseaux + les "dns-nameservers" et le nom de domaine.

Ensuite on redémarre le service réseau de la VM pour que nos modifications s'appliquent comme suite : `systemctl restart network`
Et puis on peut vérifier que notre VM à bien les 3 cartes réseaux **UP** en faisant `ip a` ou bien `ip link show`.
Et puis on teste les connectivités en faisant des `pings` (ex: `ping 192.168.1.10`, ma VM3 ping alors ma VM1)

11) Activer et configurer le Routage et la NAT sur la VM3 : 
   - Routage : 
      - Allez dans la VM3 qui fait office Routeur
      - Allez dans la console et allez dans le fichier de configuration `/etc/sysctl.conf` (Commande: `nano /etc/sysctl.conf`)
      - Ajoutez ou décommentez la ligne de configuration suivante : `net.ipv4.ip_forward=1`
      - Ensuite redémarrez la VM ou bien taper la commande suivante en console (enregistrez et quitter le fichier) : `sysctl -w net.ipv4.ip_forward=1`

   - NAT : 
      - Mettez à jour tous les paquets sur le Debian de la VM en faisant ceci : 
         - `apt update`
         NB : si cela ne fonctionne pas et que vous obtenez une erreur : 
            - Allez dans le fichier `/etc/apt/sources.list` et commentez les lignes qui commencent par un `#` (exemple: `# cdrom:[Debian GNU/Linux 12.7.0 _Bookworm_ - Official amd64 NETINST...]`)
            - Ensuite ajoutez les dépôts en ligne de Debian : 
               ```
               deb http://deb.debian.org/debian/ bookworm main contrib non-free
               deb http://deb.debian.org/debian/ bookworm-updates main contrib non-free
               deb http://security.debian.org/debian-security bookworm-security main contrib non-free
               ```

            - Enregistrez le fichier (`Ctrl+X`), quittez le et réessayez la commande `apt update`
      - Installez les paquets `iptables` : `apt install iptables`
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