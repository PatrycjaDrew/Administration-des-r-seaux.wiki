

---

**Auteurs :** De Henau Dudley, Drewnowska Patrycja, Detilleux Bruno

**Date de rédaction :** 24/11/2024

---

# Prérequis

## Modification du stockage

### Suppression de l'espace de stockage ZFS

Afin de réaliser ce laboratoire, il faudra vider l'espace de stockage ZFS pour avoir plus d'espace disponible, car l'installation des ISOs prend beaucoup d'espace.

### Création d'un nouvel espace de stockage Directory

1. Tout d'abord, il faut se rendre dans `hyp-stu-341`, puis dans `Directory`. On pourra ainsi créer un nouvel espace de stockage (de type Directory) sur l'hyperviseur.

<details>
  <summary>Image</summary>

  ![1](https://github.com/user-attachments/assets/0d728418-4bcf-43e1-8dde-da1e98cbb82e)

</details>

2. Il faut ensuite aller dans le `Datacenter`, puis dans `Storage` pour y créer un `Directory`.
<details>
  <summary>Image</summary>

![image](https://github.com/user-attachments/assets/45782057-5b7e-423c-88dd-eaa54e284ce9)
![image](https://github.com/user-attachments/assets/388f9abe-19bc-4216-9a6c-e10e773e70a5)

</details>

# Création des VMs

## Téléchargement de Windows Server

Avant d'installer Windows sur les machines virtuelles, il faut d'abord télécharger l'OS sur la machine. Pour cela, il faut télécharger `Windows Server 2022`. 

1. Pour télécharger `Windows Server`, il faut se rendre dans `Storage`, `ISO (hyp-stu-341)`, `ISO images`. Sur cette page, il faudra cliquer sur `Download from URL`.
<details>
  <summary>Image</summary>

![image](https://github.com/user-attachments/assets/a354b17a-3c07-4a93-9932-bb475d68580a)

</details>

2. Installez ensuite le `Windows Server 2022`. Vous pouvez le télécharger via ce lien : https://go.microsoft.com/fwlink/p/?LinkID=2195280&clcid=0x409&culture=en-us&country=US. Si ce lien ne fonctionne pas, rendez-vous sur cet autre lien, remplissez un formulaire, et Microsoft vous permettra gracieusement de télécharger l'ISO : https://info.microsoft.com/ww-landing-windows-server-2022.html

## Téléchargement de virtio

Afin de pouvoir attacher du matériel virtuel virtio, téléchargez cet ISO : `https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso`, exactement comme à l'étape précédente pour Windows Server 2022, et nommez-le `virtio.iso` pour le reconnaître facilement.

## Création de 2 VM avec Windows

Pour ce labo, il faudra créer 2 VMs : une pour le **serveur** et l'autre pour le **client**.

1. Faites un clic droit sur `hyp-stu-341`, puis cliquez sur `create VM` afin de créer la première VM, qui sera la **VM serveur**.

2. Dans `OS`, choisissez l'OS `Windows Server 2022` que vous avez téléchargé à l'étape précédente.
<details>
  <summary>Image</summary>

![Screenshot_6](https://github.com/user-attachments/assets/52a0183e-f777-4140-8540-a73e32a57931)

</details>

3. Dans `Disks`, sélectionnez le stockage `lvm` et assurez-vous de ne pas dépasser `50 Go` de disque dur pour la VM.
<details>
  <summary>Image</summary>

![Screenshot_3](https://github.com/user-attachments/assets/76d50427-f7f8-46bd-8b80-f32b59fcca13)

</details>

4. Dans `Network`, sélectionnez **vmbr0** pour le `Bridge`.
<details>
  <summary>Image</summary>

![Screenshot_4](https://github.com/user-attachments/assets/fafd44fc-cfbc-41bc-8f27-1d0aa1a46574)

</details>

5. Reprenez exactement les mêmes étapes pour créer la **VM client**, **MAIS** pour l'étape du `Network`, sélectionnez **vmbr1** comme `Bridge`.

# Installation de Windows Server 2022

Pour l'installation de Windows Server, référez-vous au wiki suivant : [Installation de Windows Server 2022](https://github.com/PatrycjaDrew/Administration-des-r-seaux/wiki/Installation-Windows-Serveur-2022).

*Note : Vous pouvez déjà effectuer les mêmes étapes pour la machine Windows client que nous utiliserons plus tard dans ce labo.*

# Configuration de base de Windows Server 2022

## Connexion Internet

Dans un premier temps, rendez-vous dans les paramètres de votre serveur.

<details>
  <summary>Image</summary>

![18](https://github.com/user-attachments/assets/a53255e0-71d4-4c5f-b3de-33a2b4bf768e)

</details>

Ici, il devrait apparaître les paramètres réseau de votre machine. Si rien n'apparaît, cela signifie que le pilote réseau n'est pas installé.

<details>
  <summary>Image</summary>

![19](https://github.com/user-attachments/assets/0ba7af92-ed12-4612-b171-cb01672c216c)

</details>

Accédez alors à l'explorateur de fichiers.

<details>
  <summary>Image</summary>

![20](https://github.com/user-attachments/assets/0f3b3f2f-8ff9-489d-959f-bc4bc60d634e)

</details>

Allez dans l'ISO que vous avez attaché lors de la création de la VM avec les drivers Virtio, puis lancez l'exécutable en x64.

<details>
  <summary>Image</summary>

![21](https://github.com/user-attachments/assets/3200c2cf-30f1-40a4-9927-e130e875fc94)

</details>

L'interface d'installation se lance. Cliquez sur "Next".

<details>
  <summary>Image</summary>

![22](https://github.com/user-attachments/assets/f190859a-d462-4003-a323-4f717c9b58de)

</details>

Acceptez les conditions et continuez.

<details>
  <summary>Image</summary>

![23](https://github.com/user-attachments/assets/ca8947fa-52df-419d-9920-cdd4c7e1e7cb)

</details>

Un aperçu des drivers à installer apparaît. Sélectionnez-les tous et passez à l'étape suivante.

<details>
  <summary>Image</summary>

![25](https://github.com/user-attachments/assets/48c1ad0f-a34d-47bb-a12d-05d48a92376d)

</details>

Lancez l'installation.

<details>
  <summary>Image</summary>

![25](https://github.com/user-attachments/assets/32d5ce08-671a-46c7-b982-beeb8fad4041)

</details>

Après quelques minutes, l'installation est terminée.

<details>
  <summary>Image</summary>

![26](https://github.com/user-attachments/assets/805faefb-622a-4ade-b91e-e87ac9049e59)

</details>

Les paramètres Ethernet apparaissent désormais dans le menu. Cliquez dessus pour configurer le réseau de votre machine.

<details>
  <summary>Image</summary>

![27](https://github.com/user-attachments/assets/3532d015-aee7-48f0-b407-131bcb389bc1)

</details>

Une fois la fenêtre des adaptateurs réseau ouverte, faites un clic droit et choisissez de modifier les propriétés.

<details>
  <summary>Image</summary>

![29](https://github.com/user-attachments/assets/249b5eee-38da-4bcc-86c5-aeb2c84a30ea)

</details>

Recherchez ensuite les paramètres ```Internet Protocol Version 4```.

<details>
  <summary>Image</summary>

![30](https://github.com/user-attachments/assets/aff0ce3a-c4b5-43b1-8b1a-4977554ff589)

</details>

Ici, vous pourrez configurer les paramètres réseau et DNS.

<details>
  <summary>Image</summary>

![31](https://github.com/user-attachments/assets/0c9a6256-ef82-4761-ad25-30d66f93a39b)

</details>

Une fois terminé, une fenêtre apparaît. Cliquez sur "OUI". Étant donné que c'est un serveur, nous souhaitons qu'il soit visible.

<details>
  <summary>Image</summary>

![33](https://github.com/user-attachments/assets/fb011c05-84a7-460b-9171-428fd0b97bf5)

</details>

*Note : Cela ne signifie pas que le serveur a accès au Wi-Fi.*

Pour vérifier que la connexion Internet fonctionne, ouvrez l'invite de commandes.

<details>
  <summary>Image</summary>

![34](https://github.com/user-attachments/assets/86578906-0523-42c1-bb8e-eedf3ce37e70)

</details>

Effectuez un ping vers Google.

<details>
  <summary>Image</summary>

![36](https://github.com/user-attachments/assets/507fd8a3-db58-4877-8167-de8f95553845)

</details>

Dans le tableau de bord, vous pourrez également voir l'adresse configurée pour votre machine.

<details>
  <summary>Image</summary>

![37](https://github.com/user-attachments/assets/70e096fb-3eb3-4b21-86f3-8477a15a8638)

</details>



## Paramètres NTP

Tout d'abord, les paramètres NTP (Network Time Protocol) sont, comme le nom l'indique, les paramètres liés au temps réglé sur la machine.  
Nous allons les régler en commençant par nous rendre sur le dashboard et cliquer sur les paramètres de fuseau horaire.

<details>
  <summary>Image</summary>

![37 Bis](https://github.com/user-attachments/assets/ba6898b3-ac7e-4b07-ad48-8b0f15f468e1)

</details>

Dans cette fenêtre, nous allons changer le fuseau horaire.

<details>
  <summary>Image</summary>

![38](https://github.com/user-attachments/assets/b324a814-681c-4eed-9f2f-ab43b5ccdc19)

</details>

Nous cliquons ensuite sur la liste déroulante et choisissons le fuseau horaire souhaité.

<details>
  <summary>Image</summary>

![39](https://github.com/user-attachments/assets/57ce2584-fdc0-401d-82f9-cc32378a8486)

</details>

Il suffira ensuite de valider les paramètres et quitter les réglages en validant.

<details>
  <summary>Image</summary>

![40](https://github.com/user-attachments/assets/a6b5648c-fac8-4d1b-827e-50fc83415b1e)

</details>

Enfin, sur le dashboard, nous pourrons vérifier que nos paramètres ont bien pris effet.

<details>
  <summary>Image</summary>

![41](https://github.com/user-attachments/assets/24b2f52a-6325-4e31-84f7-9bfe9eea8ef9)

</details>

## Renommage de notre serveur

Pour renommer notre machine, nous pouvons cliquer sur la partie dédiée sur notre dashboard.

<details>
  <summary>Image</summary>

![41B](https://github.com/user-attachments/assets/10f94c29-cbc4-49e1-8439-c7de39954cf9)

</details>

Nous pouvons choisir une description, mais cela ne sert à rien : il faut aller sur ```change```.

<details>
  <summary>Image</summary>

![42](https://github.com/user-attachments/assets/356c5f17-9a2a-4427-9266-8e616056bcde)

</details>

Nous choisissons un nom et pouvons ensuite cliquer sur ```OK```.

<details>
  <summary>Image</summary>

![43](https://github.com/user-attachments/assets/bac376c9-fd65-4e62-b421-a345c95733be)

</details>

Un message apparaît pour nous prévenir que nous devrons redémarrer pour que cela prenne effet. 

<details>
  <summary>Image</summary>

![44](https://github.com/user-attachments/assets/8b4eda86-69a5-4281-83ce-a033db093388)

</details>

Et enfin valider les paramètres.

<details>
  <summary>Image</summary>

![45](https://github.com/user-attachments/assets/7c6221d4-1e0f-4e81-aaf5-e727a8c001e6)

</details>

Une fois les paramètres validés, un message apparaît pour demander si nous souhaitons redémarrer maintenant. Nous pouvons le faire. 

<details>
  <summary>Image</summary>

![46](https://github.com/user-attachments/assets/e8472338-553f-4699-91e8-826c4951333c)

</details>

# Création de notre Domain Controller (DC)

Un Domain Controller permet de gérer les utilisateurs, les machines, les droits d'accès, d'attribuer les GPO, etc. C'est un composant clé dans un réseau Windows avec Active Directory. Pour créer notre DC, nous allons procéder ainsi : 

<details>
  <summary>Image</summary>

![50](https://github.com/user-attachments/assets/553da74a-52e4-43a3-bdc6-ee847cd59c59)

</details>

Nous arrivons sur cette fenêtre. Nous pouvons suivre. 

<details>
  <summary>Image</summary>

![51](https://github.com/user-attachments/assets/e6cb7a70-5574-4214-b911-e5569ffb9e63)

</details>

Nous choisissons notre type d'installation.

<details>
  <summary>Image</summary>

![52](https://github.com/user-attachments/assets/08653473-83b2-4c70-8a47-c1b492dd7844)

</details>

Nous choisissons notre serveur (le seul) et continuons. 

<details>
  <summary>Image</summary>

![53](https://github.com/user-attachments/assets/f0a233f6-f3a6-42ae-baa8-c996fa5ce331)

</details>

Un message nous prévient que des prérequis doivent être installés, nous acceptons.

<details>
  <summary>Image</summary>

![54](https://github.com/user-attachments/assets/d0983bc5-6cdd-43f9-95e4-34007306bb4a)

</details>

Nous choisissons les rôles que notre DC doit accomplir. 

<details>
  <summary>Image</summary>

![56](https://github.com/user-attachments/assets/82f14315-b5b3-40ce-8cf9-5941aae45c43)

</details>

Nous acceptons d'installer Active Directory. 

<details>
  <summary>Image</summary>

![58](https://github.com/user-attachments/assets/3f1dc3b9-de14-4bab-932f-d82aba0669fa)

</details>

Même chose pour le DHCP. 

<details>
  <summary>Image</summary>

![59](https://github.com/user-attachments/assets/966cc49b-9d95-4aca-b1fa-5ab5893193a3)

</details>

Et de même pour le DNS. 

<details>
  <summary>Image</summary>

![60](https://github.com/user-attachments/assets/31e96391-7c0a-4b54-a357-2d65eaa669e2)

</details>

Si l'on souhaite, on peut enregistrer la configuration. Nous pouvons ensuite lancer l'installation. 

<details>
  <summary>Image</summary>

![61](https://github.com/user-attachments/assets/7173579a-d12d-4f87-9a99-199ba1992aa6)

</details>

Une fois terminé, nous pouvons fermer la fenêtre. 

<details>
  <summary>Image</summary>

![64](https://github.com/user-attachments/assets/d64b1012-152e-451f-ab11-8664be519985)

</details>

# Configuration Active Directory (AD)

Nous voulons maintenant configurer notre AD fraîchement installé. Pour cela, nous nous rendons dans un premier temps sur notre dashboard. 

<details>
  <summary>Image</summary>

![65](https://github.com/user-attachments/assets/fbd2ab13-e7b3-4414-862e-cff5ae32c80f)

</details>

Nous souhaitons créer notre forêt et nommer notre root domain.

<details>
  <summary>Image</summary>

![66](https://github.com/user-attachments/assets/12846950-0419-45dd-91c7-3ee677dacd46)

</details>

Nous nous assurons que nos deux options sont bien sélectionnées et nous choisissons notre mot de passe pour notre DSRM.

<details>
  <summary>Image</summary>

![67](https://github.com/user-attachments/assets/a1f272f1-de73-4626-b526-e906b83c0de7)

</details>

Nous ne souhaitons pas de DNS delegations. Nous passons.

<details>
  <summary>Image</summary>

![68](https://github.com/user-attachments/assets/d9dee5f3-51ed-4e78-8ebc-6412d4d2033d)

</details>

Nous choisissons le nom de notre domaine NetBIOS.

<details>
  <summary>Image</summary>

![69](https://github.com/user-attachments/assets/2a06259a-8028-4e90-aa80-13946e1a6d09)

</details>

Nous gardons les paramètres par défaut ici. 

<details>
  <summary>Image</summary>

![70](https://github.com/user-attachments/assets/97d88d7c-5553-4a60-9b63-a60528352cf8)

</details>

Nous confirmons la revue.

<details>
  <summary>Image</summary>

![71](https://github.com/user-attachments/assets/06a0edaf-705c-4acf-a336-da28cf5c5107)

</details>

Et nous pouvons valider et lancer l'installation. 

<details>
  <summary>Image</summary>

![72](https://github.com/user-attachments/assets/d151eb17-5e9e-4065-8a83-5f4727ace525)

</details>

Enfin, nous pouvons vérifier si tout fonctionne en exécutant ces deux commandes : ```dcdiag``` (image1) et ```dcdiag /test:DNS``` (image2).

<details>
  <summary>Image</summary>

![73](https://github.com/user-attachments/assets/64a727be-1d84-4172-8b5a-896ff70e0151)

![73B](https://github.com/user-attachments/assets/0f8c6e0d-00da-4381-9e0d-fd9176e8f940)

</details>

À la fin de l'installation, le PC redémarre et nous pouvons voir qu'à présent, le nom de notre Active Directory se trouve sur l'écran de verrouillage de notre serveur. 

<details>
  <summary>Image</summary>

![74](https://github.com/user-attachments/assets/528fd074-ab2a-4958-b5c5-a1bdfea6202f)

</details>

# Setup de notre ADUC (Active Directory Users and Computers)

Dans l'ADUC, nous pouvons gérer nos machines, nos utilisateurs et organiser nos utilisateurs par groupes. Pour faire cela, nous allons d'abord dans notre dashboard.

<details>
  <summary>Image</summary>

![75](https://github.com/user-attachments/assets/3b7a9909-b890-4111-a60e-f6e4a6ce400d)

</details>

Cela ouvrira une fenêtre. Nous pouvons faire un clic droit sur ```stu34.lab``` et ajouter une unité organisationnelle (OU).

<details>
  <summary>Image</summary>

![76](https://github.com/user-attachments/assets/2cd3afb9-15fe-4114-a299-4acd3cd8bfbc)

</details>

Nous devons choisir le nom de notre OU. 

<details>
  <summary>Image</summary>

![77](https://github.com/user-attachments/assets/c75a80f4-a514-40c6-8f5f-b287998e082a)

</details>

Nous pouvons observer qu'elle a bien été créée. 

<details>
  <summary>Image</summary>

![78](https://github.com/user-attachments/assets/f9454968-306c-49a8-a0d5-c27790528d60)

</details>

*Note : Je conseille de créer vos deux autres OU, de la même manière que pour les utilisateurs, maintenant. Cela permettra, au moment de la création de vos groupes ou de l'ajout d'un ordinateur, que ceux-ci se créent directement au bon endroit. Vous devez créer Groupes et Ordinateurs.*

Nous pouvons maintenant créer notre utilisateur en faisant un clic droit sur notre OU utilisateurs. 

<details>
  <summary>Image</summary>

![78](https://github.com/user-attachments/assets/8bd9e530-1277-4805-b64e-a09695833f54)

</details>

Dans cette fenêtre, entrez les informations de votre utilisateur. 

<details>
  <summary>Image</summary>

![79](https://github.com/user-attachments/assets/e8b3b522-3b51-422b-90d3-c31c618fd350)

</details>

Nous pouvons ensuite régler le mot de passe et les paramètres de sécurité liés à l'authentification, comme il est démontré dans l'image suivante. 

<details>
  <summary>Image</summary>

![82](https://github.com/user-attachments/assets/d038f613-0186-4a0b-b8e7-65a3fb5a8304)

</details>

Nous pouvons finaliser l'utilisateur. 

<details>
  <summary>Image</summary>

![81](https://github.com/user-attachments/assets/ba66a91c-5968-4a71-8c71-c4e0340a06d6)

</details>

Nous pouvons à présent créer notre premier groupe. 

<details>
  <summary>Image</summary>

![83](https://github.com/user-attachments/assets/d64a00f5-e5a7-4e77-8c96-220230a02bd7)

</details>

Nous choisissons notre nom de groupe et les paramètres. 

<details>
  <summary>Image</summary>

![84](https://github.com/user-attachments/assets/72c7bf31-05a6-492d-9c1c-b13d43c54908)

</details>

Nous pouvons ensuite ajouter notre utilisateur à ce groupe. 

<details>
  <summary>Image</summary>

![85](https://github.com/user-attachments/assets/46de7bf4-21d0-4499-ae38-59b6625e7903)

</details>

Nous devons spécifier le nom du groupe et le confirmer. 

<details>
  <summary>Image</summary>

![86](https://github.com/user-attachments/assets/974bdfae-1d95-4316-9fc3-ee427b527b5d)

</details>

Nous pouvons maintenant confirmer. 

<details>
  <summary>Image</summary>

![87](https://github.com/user-attachments/assets/ede35d2a-9199-4277-aa82-4065ff9f5498)

</details>

Nous pouvons vérifier ainsi que l'utilisateur se trouve bien dans le groupe. 

<details>
  <summary>Image</summary>

![1002](https://github.com/user-attachments/assets/8ac22267-e839-47e3-b990-6313b31e54c1)

![89](https://github.com/user-attachments/assets/50ebdc12-61ed-4d0a-bd1c-5bbaf228f4a6)

</details>

# Connexion de notre client au serveur

Pour nous connecter au serveur depuis notre client, il faut d'abord installer les pilotes (comme vu plus tôt), lui attribuer les paramètres réseau suivants : 

<details>
  <summary>Image</summary>

![91](https://github.com/user-attachments/assets/dcd6eeb7-36d0-4c20-a4f8-c384c4d61333)

</details>

Nous allons ensuite renommer notre machine et l'ajouter à notre groupe créé sur notre serveur. 

<details>
  <summary>Image</summary>

![92](https://github.com/user-attachments/assets/db3abfec-0975-4c50-9398-cca32e89c939)

![93](https://github.com/user-attachments/assets/a137c258-5ac4-46bd-aad4-dd7f6a04c88b)

</details>

C'est ici que nous lions notre machine client au serveur en spécifiant le domaine auquel elle appartient. 

<details>
  <summary>Image</summary>

![94](https://github.com/user-attachments/assets/77312279-996e-4b0e-bb2c-f315563c65a0)

</details>

Une fenêtre apparaît demandant de spécifier l'utilisateur. 

<details>
  <summary>Image</summary>

![95](https://github.com/user-attachments/assets/9910774c-9ec3-44cf-8047-e9ef75c82cd9)

</details>

Deux fenêtres apparaissent. L'une disant que la machine a bien été ajoutée au domaine et l'autre qu'il est à présent nécessaire de redémarrer la machine. 

<details>
  <summary>Image</summary>

![96](https://github.com/user-attachments/assets/6bc404d0-93f3-4f59-9729-af4f78932484)

![97](https://github.com/user-attachments/assets/8df13ff3-4c6b-431c-9bf8-4f5fbf642193)

</details>

Au redémarrage, nous pouvons maintenant nous connecter avec notre utilisateur. 

<details>
  <summary>Image</summary>

![99](https://github.com/user-attachments/assets/21d01563-e7f0-4644-bc7e-65baac8090b6)

</details>

Et du côté de notre serveur, nous pouvons voir que notre machine client apparaît dans nos ordinateurs. 

<details>
  <summary>Image</summary>

![101](https://github.com/user-attachments/assets/47d2f3a4-22d7-485e-8f55-b4e62a729ec9)

</details>

Si ce n'est pas le cas, elle se trouve peut-être dans "computers". Il suffit de faire un clic droit sur la machine, de cliquer sur "move", et de choisir le dossier. 

<details>
  <summary>Image</summary>

![100](https://github.com/user-attachments/assets/574512af-1bbf-452b-a651-5b1d7c9efee6)

</details>

# Création de notre GPO

Depuis le dashboard, nous nous rendons dans les paramètres de GPO. 

<details>
  <summary>Image</summary>

![103](https://github.com/user-attachments/assets/854347cf-abd7-4400-b0c6-7cb01d125591)

</details>

Ensuite, nous pouvons créer une nouvelle stratégie de groupe. 

<details>
  <summary>Image</summary>

![105](https://github.com/user-attachments/assets/3517128e-0ac6-4e54-b4ed-820443f74eac)

</details>

Nous choisissons le nom. 

<details>
  <summary>Image</summary>

![106](https://github.com/user-attachments/assets/86376472-dc55-4920-b2da-6e260da311d5)

</details>

Nous pouvons ensuite éditer les politiques par défaut. 

<details>
  <summary>Image</summary>

![107](https://github.com/user-attachments/assets/61db4a73-1090-498c-a325-7c8e0a55c13b)

</details>

Cela ouvre une nouvelle fenêtre, nous nous rendons ici : 

<details>
  <summary>Image</summary>

![108](https://github.com/user-attachments/assets/76cf3dac-532c-432d-ba4a-c724b1a35f2a)

![109](https://github.com/user-attachments/assets/bd29e6a1-d4d0-440a-9ced-6e4c4726c09d)

</details>

Ensuite, nous allons activer les options dans les deux dossiers suivants. (Enabled doit être coché sur les deux)

<details>
  <summary>Image</summary>

![110](https://github.com/user-attachments/assets/126d3536-a6b6-45cf-8950-fd85dd46cf5b)

![111](https://github.com/user-attachments/assets/a4264fe0-2119-48be-994a-ca4255b5eec3)

</details>

Ensuite, nous allons ajouter les GPO nécessaires pour les mots de passe.

<details>
  <summary>Image</summary>

![112](https://github.com/user-attachments/assets/0f1d9912-9590-41c3-8b2e-1cd142d3cbe9)

</details>

Et on active le paramètre. 

<details>
  <summary>Image</summary>

![113](https://github.com/user-attachments/assets/6207cbb6-db9a-4ed2-8145-29824440b25a)

</details>

Nous allons maintenant activer le RDP. 

<details>
  <summary>Image</summary>

![115](https://github.com/user-attachments/assets/fa53e9a0-1d2c-44ae-aad9-279a7eb2f45b)

![116](https://github.com/user-attachments/assets/8517b0f0-2f02-4a25-a68e-34db3a6c94cc)

</details>

Il faut maintenant lier notre GPO à notre groupe d'utilisateurs. De retour dans la fenêtre Group Policy Management.

<details>
  <summary>Image</summary>

![117](https://github.com/user-attachments/assets/b7763bfe-1933-4ae5-9cdc-5e42c8a8e444)

</details>

Et lier notre nouveau GPO.

<details>
  <summary>Image</summary>

![118](https://github.com/user-attachments/assets/2003d7cf-d652-450f-a7bf-33feecb54738)

![119](https://github.com/user-attachments/assets/38353a6a-253d-407c-b1c7-f9574a7078a6)

</details>

Nous pouvons vérifier que notre GPO a été lié au groupe.

<details>
  <summary>Image</summary>

![120](https://github.com/user-attachments/assets/ecf70e4c-6bc1-46da-a77f-415ef49213ce)

</details>

Nous allons ensuite ajouter notre groupe au Security Filtering. 

<details>
  <summary>Image</summary>

![121](https://github.com/user-attachments/assets/0bcabc39-30fc-40ec-97ff-25b56bb12e13)

![122](https://github.com/user-attachments/assets/28e7021a-776b-4b61-9ce8-83153197584d)

</details>

Et on va supprimer le reste des utilisateurs. 

<details>
  <summary>Image</summary>

![123](https://github.com/user-attachments/assets/76267829-506e-4186-bf39-5974fabe1879)

</details>

Et nous confirmons les alertes. 

<details>
  <summary>Image</summary>

![125](https://github.com/user-attachments/assets/0653a49e-e222-47cd-be96-55d1dd6c74dc)

![126](https://github.com/user-attachments/assets/2ba33d49-94d3-44cf-bbc4-59dfafc19fba)

</details>

Et pour tester notre GPO, j'active le RDP sur mon serveur.

<details>
  <summary>Image</summary>

![128](https://github.com/user-attachments/assets/bd416a45-19f5-4398-ae3b-c83056829386)

</details>

Pour pouvoir le tester depuis mon client.

<details>
  <summary>Image</summary>

![129](https://github.com/user-attachments/assets/f5f379e1-99ca-4ccd-994b-aeb7fc8914e5)

![132](https://github.com/user-attachments/assets/ffe92f69-9f8d-418f-8c92-73688db83361)

</details>

Et voilà que ça fonctionne. 

<details>
  <summary>Image</summary>

![133](https://github.com/user-attachments/assets/0a069fab-0b8c-4617-ba24-cbd629e86949)

</details>

---

# Questions
**1. A quoi correspond l’acronyme “FSMO” dans le cadre de ce cours ? Expliquez brièvement le concept associé.**

FSMO, c'est-à-dire Flexible Single Master Operation, est un ensemble de rôles dans l'Active Directory qui sont de la responsabilité d'un contrôleur de domaine.

Il y a 5 rôles FSMO : 
1. Maître du schéma 
2. Maître d'attribution des noms de domaines
3. Maître RID
4. Emulateur PDC
5. Maître d'infrastructure 

**2. Qu’est-ce qu’une GPO ? À quoi ça sert ?**

GPO ou Group Policy Object est une méthode qui permet de gérer, configurer et sécuriser un ensemble d'ordinateurs et l'environnement de travail des utilisateurs. Elles permettent de simplifier l'administration d'un réseau en gérant les configurations de manière centralisée et sur un grand nombre de machines.

Cela sert principalement à la gestion de paramètres de sécurité, comme par exemple les mots de passe ou le verrouillage de sessions, à l'installation de mises à jour automatiques de logiciels, à l'automatisation de certaines tâches, et à limiter les permissions des utilisateurs sur les machines.

**3. Dans les User Groups, quelle est la différence entre un Security Group et un Distribution Group ? Quels sont les scopes possibles d’un Security Group et à quoi correspond chaque scope ?**

Dans les User Groups, la différence entre un Security Group et un Distribution Group réside dans leur utilisation : un Security Group sert à gérer les permissions et l'accès aux ressources dans Active Directory, tandis qu’un Distribution Group est uniquement destiné à faciliter l'envoi d'e-mails à plusieurs utilisateurs sans intervenir sur les permissions.

Les scopes possibles d’un Security Group sont Domain Local, Global et Universal. Le scope Domain Local permet d’attribuer des permissions aux ressources d’un domaine spécifique, le scope Global est utilisé pour gérer les utilisateurs et permissions à travers plusieurs domaines, et le scope Universal permet d’appliquer des permissions sur l’ensemble des domaines d’une forêt Active Directory.

