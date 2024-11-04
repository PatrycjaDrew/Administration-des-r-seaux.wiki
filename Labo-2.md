---
**Auteurs :** De Henau Dudley, Drewnowska Patrycja, Detilleux Bruno

**Date de rédaction :** 3/11/2024

---
# Procédure du Labo

## Setup De Notre Deuxième Proxmox

### Installation et Connexion

Les instructions sont similaires à celles du laboratoire 1. Voici les points différents auxquels il faut faire attention lors de l'installation de notre deuxième Proxmox : 
   1) Lors du paramétrage du réseau de notre Proxmox, il faudra : 
      - **Management Interface** : Il faut ici choisir l'adaptateur réseau ayant la même adresse MAC que le bridge `mgmt` du Proxmox.
      - **Hostname (FQDN)** : `hyp-stu-GUID2.ephec.lab`
      - **IP Address** : `172.16.0.2GUID`

      ![fbvoiefopejfr](https://github.com/user-attachments/assets/9eb076b7-8cd3-4c7a-9cdf-5a2b5322ee04)

      Le reste est identique au [Labo 1](https://github.com/PatrycjaDrew/Administration-des-r-seaux/wiki/Labo-1#installation-et-connexion-%C3%A0-notre-premier-proxmox-). Ici, l'adaptateur réseau n'est pas correctement choisi. Si c'est votre cas, pas de panique, nous reviendrons sur la solution plus tard.

      ![Sans titre](https://github.com/user-attachments/assets/19cb8a51-21c1-4d22-9eb0-527c9c457c46)
      (Emplacement où l'on trouve l'adresse MAC de notre bridge `mgmt`)

   2) Pour ce qui est de la connexion, cela se fait toujours depuis la machine "jump" sur laquelle on doit se connecter en RDP. Cependant, le lien à utiliser change. L'URL de ce Proxmox devrait ressembler à ceci : `https://172.16.0.2{GUID}:8006/`

      ![Adresseproxmox2guijump](https://github.com/user-attachments/assets/b37955c0-e6bb-4c77-ba6b-7f676400856b)

   3) Enfin, une fois que l'on s'est assuré que le Proxmox est accessible depuis le web, nous pouvons accéder à notre machine en CLI. Nous en aurons besoin pour finaliser 2-3 détails de configuration.

      ![accescliproxmox2](https://github.com/user-attachments/assets/28b9cdf8-430b-4ef4-9149-7fe7de0ba198)

### Installation de Repos alternatifs

Lors de l'installation de Proxmox, les repos installés sont ceux de la version payante de Proxmox. Dans un environnement de production à usage éducatif, nous souhaitons passer aux repos alternatifs qui sont gratuits.

   1) Pour cela, il va falloir supprimer les repositories déjà installés. Il suffit de se rendre dans ce dossier `/etc/apt/sources.list.d/*` et de les supprimer tous.
      ![Suppressiondesrepopreexistant](https://github.com/user-attachments/assets/1d55395b-9e17-4f90-a654-efff362ec36c)

   2) Une fois cela fait, ajoutez les repos souhaités dans le fichier de configuration source `/etc/apt/sources.list` et ajoutez-y les adresses de nos repos : 
      ![Capture d’écran 2024-10-26 143021](https://github.com/user-attachments/assets/5ab5a129-dba8-4142-ab29-9f3643f16a57)

      Une fois sauvegardé, vous pouvez vérifier si ceux-ci fonctionnent en exécutant la commande `apt update`.

      ![aptupdatereussi](https://github.com/user-attachments/assets/6024cb27-2ccc-449e-bc92-58bd132fa166)
      Si vous avez une erreur notant que le repo n'est pas accessible, c'est probablement dû à une faute de frappe dans un des repos que vous avez ajoutés dans `sources.list`.

      Si vous le souhaitez, vous pouvez déjà mettre à jour les paquets installés sur votre machine.

### Debug Choix adaptateur Proxmox

Si vous avez été distrait lors de l'initialisation de votre Proxmox et que le mauvais adaptateur réseau a été installé, pas de soucis. Dans l'interface CLI de Proxmox, il est possible de résoudre ce problème :

   1) Une fois connecté dans le CLI (processus de connexion décrit plus haut), vous pouvez modifier le fichier `/etc/network/interfaces`.

   2) Une fois dans le fichier, vous pouvez modifier l'adaptateur réseau. (Pour connaître l'adaptateur réseau auquel votre Proxmox doit être connecté, vous pouvez vous référer au point 1 de l'installation du Proxmox). Il vous suffit à partir de là de changer le nom de l'adaptateur réseau avec celui dont vous avez besoin : 
      ![fichierconfinterface](https://github.com/user-attachments/assets/2c585eaf-a55c-4e09-82ef-af5a499c44fb)
      Note : il faudra aussi désactiver l'interface non utilisée avec laquelle on a configuré Proxmox, comme entouré en rouge sur le schéma.

   3) Une fois fini, il suffit d'entrer la commande `systemctl restart networking` pour que les nouveaux paramètres soient pris en compte.

## Préparation / Mise en place des différents réseaux
### Création des 3 nouveaux Linux Bridges
- Un bridge appelé `san` : 
   - Adresse IP : `10.250.3.34` (et pour le deuxième Proxmox : `10.250.3.234`)
   - On le lie à l'interface physique connectée au réseau `san` qui est `enp6s20` dans notre cas
   - On met un MTU de `9000` (si jamais en interface graphique vous avez une erreur qui vous empêche de le mettre reportez-vous à la rubrique [Troubleshoot MTU](https://github.com/PatrycjaDrew/Administration-des-r-seaux/wiki/Labo-2#troubleshoot-mtu-))

![Config-Bridge-San](https://github.com/user-attachments/assets/8b54eef0-2af7-46b5-b5ee-448f1b58d2b6)

- Un bridge appelé `migration` : 
   - Adresse IP : `10.250.34.34` (et pour le deuxième Proxmox : `10.250.34.234`)
   - On le lie à l'interface physique connectée au réseau `mig` qui est `enp6s19` dans notre cas

![Config-Bridge-Mig](https://github.com/user-attachments/assets/9e969547-6f9a-45d1-94b7-22016b28d0e4)

- Un bridge appelé `lan` : 
   - Pas d'adresse IP !
   - On active les VLANs
   - On le lie à l'interface physique connectée au réseau `lan` qui est `enp6s21` dans notre cas

![Config-Bridge-Lan](https://github.com/user-attachments/assets/569bf8cf-889f-402e-809c-dda528ccf4e5)

**Après ça vous devriez avoir une configuration réseau qui ressemble à celle-ci :**

![Config-Reseau-Proxmox341](https://github.com/user-attachments/assets/a87ec45b-06d1-4bd8-be3c-bf3bd6f10c9a)

---

## Troubleshoot MTU
- Il faut aller modifier directement le fichier de configuration `/etc/network/interfaces` dans le Proxmox en CLI.
- On ajoute alors la ligne `mtu 9000` au niveau de l'interface adéquate, `enp6s20` dans notre cas

![Config-Shell-MTU-San](https://github.com/user-attachments/assets/43e10d96-8b60-40f3-af1f-4279301595da)

## Création d'un Cluster
__Dans notre cas le cluster à déjà été fait, certaines fenêtres ne sont plus modifiable et donc non présentable__
- Dans notre **premier** hyperviseur (contenant nos VMs) nous allons créer un Cluster comme suit (encadrés rouge) : 
> Nous pouvons voir que nous sommes dans notre Premier Proxmox grâce à l'adresse IP dans la barre de navigation (encadré en vert).

![Cluster-Creation1](https://github.com/user-attachments/assets/45b83031-b1fa-4f24-bf5a-73772da9a027)

- Nous nommons notre cluster `cluster-34` et nous le lions au réseau `mig` défini un peu plus tôt

![Cluster-Creation2](https://github.com/user-attachments/assets/57c8fc5c-e6b5-4bd8-8992-cbb047d3621b)

- Avant d'aller sur notre **deuxième** hyperviseur pour l'ajouter au Cluster nous avons besoin des infos contenue dans le **premier** hyperviseur : 

![Join-Cluster3](https://github.com/user-attachments/assets/a6d49094-546d-4df2-9f20-c9b254ca35bb)

- On clique sur le bouton `Copy Information`

![Join-Cluster2](https://github.com/user-attachments/assets/680956db-5ade-45a3-bf91-31b081bc0dfa)

- On va dans notre **deuxième** hyperviseur pour l'ajouter au cluster (en collant les informations copiée du premier hyperviseur)

![Join-Cluster3](https://github.com/user-attachments/assets/1f50e456-1476-44bd-a5d2-d490714cbfe2)

> Une fois un cluster créé il est impossible de le modifier ou de le supprimer... Le seul moyen est de ré-installer les hyperviseurs et tout reconfigurer depuis le début.

- Pour terminer on doit définir le réseau `migration` au Cluster afin qu'il sache quel réseau utiliser lors de migrations : 

![Migration-settings1](https://github.com/user-attachments/assets/f9f98761-19a2-43f6-ba08-82eac6537573)

![Migration-settings2](https://github.com/user-attachments/assets/7bd7ff94-2d3d-4ea2-bb57-dfdeee7ffff1)


- Une fois les procédures précédentes terminées vous devriez obtenir une configuration comme suit : 

![Cluster-Config](https://github.com/user-attachments/assets/73bdb06a-939e-47af-9e2d-77931a3b0418)


*Faute d'avoir réalisé les procédures avant de rédiger ce rapport il nous est impossible de montrer certaines fenêtres qui apparaissent lors de la configuration d'un Cluster. Cependant si vous respectez scrupuleusement nos consignes tout devrait bien se dérouler pour vous.*


## Configuration du SAN
- On va créer un nouvel espace de stockage `iSCSI` : 

![New-storage-iSCSI](https://github.com/user-attachments/assets/c16d07f4-cf79-4585-8e66-d047ec448f28)

- On complète les champs en faisant attention à ceci : 
   - Le portail étant `10.250.HYPID.1` (donc `10.250.3.1` dans notre cas)
   - On choisit bien la target correspondant à notre groupe c'est à dire `34`
   - On met le champs **Nodes** sur `All (No restrictions)`

![Config-storage-iSCSI](https://github.com/user-attachments/assets/2f13d371-59ba-4178-9e77-b1f8d5ed35c1)


- Ensuite on crée un nouveau `LVM` au niveau du Datacenter : 

![New-LVM](https://github.com/user-attachments/assets/8474789b-0d64-4299-8c2c-6f1174e57ecb)

- On complète les champs en faisant attention à ceci : 
   - On choisit notre disque `iSCSI` comme stockage de base
   - On choisit le volume de base portant le numéro de notre groupe (donc `34`)
   - On met le champs **Nodes** sur `All (No restrictions)`
   - Et on coche l'option `Shared`

![Config-LVM](https://github.com/user-attachments/assets/93291fa3-0fef-480d-b9ba-b948262fafa9)

---

## Validation
**Vous avez désormais fini de mettre en place un Cluster d'hyperviseurs Proxmox.**  
- Vous pouvez alors tester les connectivités entre vos VMs en faisant des Pings.  
- Puis vous pouvez déplacer l'interface de vos deux VMs vers le nouveau Linux Bridge `lan`.
  
<img width="458" alt="Changing-Interface-VM101-VM102" src="https://github.com/user-attachments/assets/0f92204f-ec49-4a2d-a9c5-79de6512d7aa">

- Ensuite vous pouvez migrer une de vos VMs dans le **deuxième** hyperviseur comme suit :  
   - Tout d'abord vous devez changer le média CD/DVD en le mettant sur `none` car il ne peut pas migrer l'image de l'OS : 

<img width="960" alt="Changing-storage-VM101" src="https://github.com/user-attachments/assets/2c9f1ab6-e2f1-4a7d-8f21-7e18426ad514">

<img width="307" alt="Changing-storage-VM101-config" src="https://github.com/user-attachments/assets/45763dfb-2b73-468d-bdbe-910af087e983">

   - Vous pouvez maintenant migrer votre VM :  
      `VM 101` --> `Migrer`
*NOTE : Le disque de destination à sélectionner doit être du même type. Ici, sur l'hyperviseur 2, il a fallu créer un ZFS en miroir (mirror 0) comme on l'a déjà fait au [labo 1](https://github.com/PatrycjaDrew/Administration-des-r-seaux/wiki/Labo-1#cr%C3%A9ation-de-notre-volume-zfs-) pour stocker nos 3 VMs. Pour créer votre disque ZFS, référez-vous au Labo 1.*
![image](https://github.com/user-attachments/assets/9432a2e2-faa3-4079-b914-b126b8b74dd5)
![Sans titre](https://github.com/user-attachments/assets/62fe59ee-c220-41e9-9077-411b2b23ce97)

  > Attention à choisir comme espace de stockage de destination le VMs (ZFS) créer !  
- Vous pouvez vérifier si elles savent toujours se ping, ce qui doit être le cas si vous avez tout bien fait comme il faut !