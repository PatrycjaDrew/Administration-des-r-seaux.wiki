---

**Date :** 17 octobre 2024

**Auteurs :** De Henau Dudley, Drewnowska Patrycja, Detilleux Bruno

**Date de rédaction :** 25/10/2024

---
## L'infrastructure réseau à la fin de ce Labo :  

<img width="686" alt="image" src="https://github.com/user-attachments/assets/2be1389b-0d97-4a2b-ae90-f48f2b451661">

# Procédure du Labo : 

## Installation et connexion à notre premier Proxmox : 
1) Allez sur le Site Web `https://hyp-03.lssystem.be`
2) Authentifiez vous avec le user et le mot de passe fournit : 
   - User : `stuGID` 
      > Ex: stu34
   - Mot de passe : `Test1234`
      > Faites attention de bien choisir le **Realm** `Proxmox VE authentication server`

<img width="272" alt="image" src="https://github.com/user-attachments/assets/f591f8be-66b5-41c0-b416-f3247312e5a6">

3) Changez le mot de passe en allant sur l'onglet en haut à droite `stu34@pve` --> `Mot de passe`.

<img width="154" alt="image" src="https://github.com/user-attachments/assets/745390c8-65cc-4eb4-ba39-ec8d66407b3e">

4) Puis allez sur `4341 (hyp-stu-341)`, cliquez sur l'onglet `console` et cliquez sur `Start now`

<img width="960" alt="image" src="https://github.com/user-attachments/assets/112fe90d-a154-40b9-8602-2f36fec3ecf0">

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

6) Connectez vous à distance (en RDP via l'application `Bureau à distance` de Windows) sur une machine dans le LAN du Labo (donc sur le réseau de l'école) avec l'adresse IP fournie dans le PDF :
   > Ex: `193.190.65.82:33893`

<img width="469" alt="image" src="https://github.com/user-attachments/assets/453d4f38-23fe-483b-a01c-ced693e1b661">

<img width="258" alt="image" src="https://github.com/user-attachments/assets/da94ca9f-5685-4b8a-8d6f-7aae6233cda3">

   - Connectez vous avec le user et le mot de passe du point 2) : 

<img width="236" alt="image" src="https://github.com/user-attachments/assets/13121b8c-c407-4b5b-b455-4a325dca00d3">

7) Connectez vous au Proxmox qu'on vient d'installer : 
   - Allez sur Firefox et entrez l'adresse IP de votre Hyperviseur Proxmox que vous avez définit lors de l'installation
      > `172.16.0.34:8006` dans notre cas avec le port par défaut qui est `8006`
   - Ensuite connectez vous avec les identifiants et mot de passe que vous avez définit lors de l'installation et prenez le **Realm** `Linux PAM standard authentication`

<img width="917" alt="image" src="https://github.com/user-attachments/assets/7548b430-de0d-462c-b599-f80edc888a5b">

---

## Création de nos 2 Linux Bridge : 
1) **Pour créer 2 `Linux Bridge`** : 
   - Cliquez sur votre Hypeviseur 
      > Ex: `hyp-stu-341`
   - Allez dans l'onglet `Network` et cliquez sur `Create`--> `Linux Bridge`

<img width="917" alt="image" src="https://github.com/user-attachments/assets/dd7a37a3-1b4c-4a25-8048-a7ba91cbd54a">

   - Vous pouvez tout laisser par défaut ou définir vous même l'adresse IP de l'Hyperviseur dans ce *Réseau Virtuel* et choisir le port du Réseau 
      > Ex: vmbr0
<img width="370" alt="image" src="https://github.com/user-attachments/assets/d19e3af3-3380-4e39-b0e0-28ca4970eae8">

   - Cliquez ensuite sur `Apply Configuration`

<img width="731" alt="image" src="https://github.com/user-attachments/assets/cfd373d8-8715-4e54-9c4c-c803c6ba7322">

---

## Création de notre volume ZFS : 

 **Pour créer un volume `ZFS` en `RAID 1`** : 

   1) Clique sur l'Hypervisor :  

![UDS-10-25-2024_11_31_AM](https://github.com/user-attachments/assets/62a78ba6-796e-4af6-9d4e-ab481820315e)

   2) Ensuite, clique sur les paramètres de Disques. Une fois la catégorie sélectionnée, on peut ensuite entrer dans la section ZFS : 

![UDS-10-25-2024_11_32_AM](https://github.com/user-attachments/assets/4a9accab-2a84-4984-be61-07652d0c350b)

   3) Nous pourrons enfin en créer un en cliquant sur "Créer un ZFS".

![UDS-10-25-2024_11_29_AM](https://github.com/user-attachments/assets/3eabbae3-3849-4831-8283-cc5c72fd66c5)

   4) Une fois arrivé ici, on va pouvoir ajouter les disques que l'on souhaite utiliser pour créer notre ZFS (ici, il n'y a plus de disque disponible étant donné que le ZFS était déjà créé).
      Nous souhaitons aussi que ces deux disques soient mis en miroir (RAID 1) et donner un nom à notre ZFS (ici "VMs" car le disque sera utilisé uniquement pour l'espace de stockage des VMs).

![UDS-10-25-2024_11_29_AM (1)](https://github.com/user-attachments/assets/65a57765-1efd-40ef-b682-5246c30c701e)
* - Emplacement où se trouvent les disques libres ajoutables à notre ZFS.



---

## Création de nos 3 VMs : 

### Créer des `VMs` dans notre Proxmox : 
1) **Configuration des VMs avant démarrage** : 
   - Cliquez sur le bouton `Create VM` en haut à droite :

<img width="916" alt="image" src="https://github.com/user-attachments/assets/a4a0434c-622e-4a93-b833-3b8a6d5f5c3a">
 
   - Dans la première fenêtre vous pouvez tout laisser par défaut (excepté le *Nom* et le *VM Id* où vous pouvez mettre ce que vous voulez afin de mieux vous y retrouver) : 

<img width="433" alt="image" src="https://github.com/user-attachments/assets/084ad88f-7af5-4b05-aa4d-3158362f23dc">

   - Dans la deuxième fenêtre dans le champs `Image ISO` choisissez l'image que vous avez installé au point 9) : 

<img width="477" alt="image" src="https://github.com/user-attachments/assets/6555ace2-02ba-4cc7-a117-0c1f2ee2221a">

   - Dans la troisième fenêtre `Système` laissez tout par défaut
   - Dans la quatrième fenêtre choisissez une taille de disque appropriée à allouer à votre VM (Nous avons décidez d'allouer 2.5Gb dans notre cas mais nous vous conseillons 4Gb pour éviter d'éventuelles problèmes) : 

<img width="434" alt="image" src="https://github.com/user-attachments/assets/4b963c5c-9b59-4afe-9213-0f3d71bb9e77">

   - Dans la cinquième et la sixième fenêtre laissez tout par défaut (fenêtre `Processeur` et `Mémoire`)
   - Dans la septième fenêtre `Réseau` choisissez le port du réseau auquel vous voulez la connecter (ex: `vmbr1` pour la VM1) : 

<img width="431" alt="image" src="https://github.com/user-attachments/assets/f98b1b92-8555-41d3-8319-24ce457d744f">

   - Ensuite confirmer à la dernière fenêtre la config

2) **Installation de Debian sur nos VMs** : 
   - Cliquez sur votre VM créée et allez dans l'onglet `Console` --> `Start now` : 
   - Ensuite commencez l'installation en sélectionnant `Graphical Install` et suivez la procédure (Vous pouvez choisir les paramètres que vous voulez pour la VM ou bien mettre les mêmes que nous)
   - Choisissez la langue, le pays et le clavier que vous voulez
   - L'installeur nous dit que la résolution DHCP à échoué et nous propose de configurer le réseau nous même : 

<img width="671" alt="image" src="https://github.com/user-attachments/assets/3873cfd4-b540-4f9a-950b-95f60c51d860">

   - Indiquez l'adresse IP que vous voulez attribuer à notre VM : 

<img width="673" alt="image" src="https://github.com/user-attachments/assets/043cbb1f-b307-41ca-a969-507ffd4eb643">

   - Indiquez la passerelle par défaut qui est votre VM Routeur : 

<img width="673" alt="image" src="https://github.com/user-attachments/assets/31df6275-d8cd-4917-8a9d-a032a2b8fbc1">

   - Indiquez le serveur de noms : 

<img width="671" alt="image" src="https://github.com/user-attachments/assets/04fd4cac-af3a-4b64-90da-3359525d2137">

   - Indiquez ensuite le nom de la machine qui est un mot unique et qui identifie le système dans le réseau
   - Indiquez ensuite le nom de domaine (dans notre cas `formation.lab`) : 

<img width="671" alt="image" src="https://github.com/user-attachments/assets/86fb9f08-b382-4161-bb35-7634f64a23f4">

   - Créez le mot de passe du "Superutilisateur", le nom complet du nouvel utilisateur, l'identifiant et le mot de passe de celui-ci
   - Pour le partitionnement des disques choisissez `Assisté - utiliser un disque entier` : 

<img width="670" alt="image" src="https://github.com/user-attachments/assets/1dc33ceb-b0b7-4a26-8839-ff7bc2414f50">

   - Ensuite vous sélectionnez le disque, vous choisissez l'option `Tout dans une seule partition (recommandé pour les débutants)` et puis vous appliquez les changements
   - Il va alors effectuer l'installation et puis vous demandez si il faut analyser d'autres supports, vous cliquez sur "**Non**"
   - Pour la configuration des gestions de paquets : 
      - Il va vous proposer de trouver un miroir de l'archive Debian, sur les VMs non connectées au réseau `vmbr0` (qui est le réseau connecté à internet) il ne sera pas possible de mentionner des archives.
      - Laissez par défaut et cliquez sur "**continuer**".
      - Arrivez à la page de sélection de l'environnement de bureau laissez également tout par défaut ! 
      - L'étape crucial est l'installation du GRUB ! Dites "**OUI**" pour l'installer !
      - Choisissez ensuite votre disque sur lequel l'installer : 

<img width="671" alt="image" src="https://github.com/user-attachments/assets/fa5a9847-0030-4279-9aa7-f262d25af39c">
 
   - Lorsque votre VM est installée, démarrez là et connectez vous avec vos identifiants définit lors de l'installation
   - Ensuite mettez les configs que vous voulez ;)

### Spécificité de notre VM3 Routeur : 
 
Notre VM3, qui est le `Routeur/Switch` de notre petite infrastructure réseau, est connectée aux 3 `Linux Bridge` créé.

Par défaut nos VMs n'ont qu'une carte réseau, pour pouvoir la connecter à plusieurs réseau il faut alors ajouter des cartes réseaux.

Pour se faire nous avons fait comme ceci : 
   - Cliquez sur la VM
   - Allez dans l'onglet `Matériel`
   - Cliquez sur le menu `Ajouter` --> `Carte Réseau`

<img width="918" alt="image" src="https://github.com/user-attachments/assets/5c8a4d53-60c5-4358-bc65-ad58c31bc69b">

   - Choisissez le `Port` et cliquez sur `Ajouter`

<img width="364" alt="image" src="https://github.com/user-attachments/assets/d165d963-ea33-480e-9884-43b4d60706ac">

   - Ensuite allez dans votre VM dans le fichier de Config `/etc/network/interfaces`
   - Prenez exemple sur notre fichier de config suivant où nous avons 3 cartes réseaux et donc 3 réseaux auquel notre VM est connectée. 
      - On attribue une adresse IP dans chacun des réseaux
      - On mentionne les "dns-nameservers"
      - On mentionne aussi un nom de domaine
      - On définit la passerelle par défaut

<img width="675" alt="image" src="https://github.com/user-attachments/assets/1773df08-b4b4-4b69-88e6-2de1a5f6e234">

   - Ensuite vous pouvez redémarrer le service réseau de la VM pour que vos modifications s'appliquent : 

      ```systemctl restart network```

   - Et puis vous pouvez vérifier que votre VM à bien les 3 cartes réseaux **UP** en faisant `ip a` ou bien `ip link show`.
   - Et pour finir vous pouvez tester les connectivités en faisant des `pings` 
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

      - Ensuite redémarrez la VM ou bien tapez la commande suivante en console : 

         ```sysctl -w net.ipv4.ip_forward=1```

   - **NAT**: 
      - Mettez à jour tous les paquets sur le Debian de la VM en faisant ceci : 
         
         ``` apt update ```
         
         > NB : si cela ne fonctionne pas et que vous obtenez une erreur suivez la section [*Troubleshooting Dépôts Debian*](https://github.com/PatrycjaDrew/Administration-des-r-seaux/wiki/Labo-1#troubleshooting-d%C3%A9p%C3%B4ts-debian-) : 
            
      - Installez les paquets `iptables` :

         ```apt install iptables```

      - Ensuite tapez les commandes suivantes afin de laisser passer les requêtes des 2 réseaux vers internet (et entre eux car `iptable` est un pare-feu) : 

         ```
         iptables -t nat -A POSTROUTING -o ens18 -j MASQUERADE
         iptables -A FORWARD -i ens19 -o ens20 -j ACCEPT
         iptables -A FORWARD -i ens20 -o ens19 -j ACCEPT
         ```
         > La première ligne permet d'autoriser le trafic sortant tandis ce que les 2 autres lignes autorisent les communications entre les 2 réseaux LAN

      - Ensuite enregistrez les règles que vous venez d'établir pour qu'elles persistent après un redémarrage : 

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