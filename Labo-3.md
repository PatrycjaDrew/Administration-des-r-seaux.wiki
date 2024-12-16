---
**Auteurs :** De Henau Dudley, Drewnowska Patrycja, Detilleux Bruno

**Date de rédaction :** 24/11/2024

---

# Prérequis

## Modification du stockage

### Suppression de l'espace de stockage ZFS

Afin de réaliser ce laboratoire, on va devoir vider l'espace de stockage ZFS pour avoir plus d'espace disponible, car l'installation des ISOs prend beaucoup d'espace.

### Création d'un nouvel espace de stockage Directory

1. Tout d'abord il faut se rendre dans dans `hyp-stu-341` et puis se rendre dans `Directory`. On va ainsi pouvoir créer un nouvel espace de stockage (de type Directory) sur l'hyperviseur.

<details>
  <summary>Image</summary>

  ![1](https://github.com/user-attachments/assets/0d728418-4bcf-43e1-8dde-da1e98cbb82e)

</details>

2. Il faut ensuite aller dans le `Datacenter` et puis dans `Storage` et y créer un `Directory`.
<details>
  <summary>Image</summary>

![image](https://github.com/user-attachments/assets/45782057-5b7e-423c-88dd-eaa54e284ce9)
![image](https://github.com/user-attachments/assets/388f9abe-19bc-4216-9a6c-e10e773e70a5)

</details>

# Création des VMs

## Téléchargement de Windows Server

Avant d'installer Windows sur les machine virtuelles il faut d'abord télécharger l'OS sur la machine. Pour faire cela, il faut télécharger `Windows Server 2022`. 

1. Pour télécharger `Windows Server` il faut se rendre dans `Storage`, `ISO (hyp-stu-341)`, `ISO images` et dans cette page on va devoir cliquer sur `Download from URL`.
<details>
  <summary>Image</summary>

![image](https://github.com/user-attachments/assets/a354b17a-3c07-4a93-9932-bb475d68580a)

</details>

2. Ici on va devoir installer le `Windows Server de 2022` et on peut faire cela en utilisant ce lien : https://go.microsoft.com/fwlink/p/?LinkID=2195280&clcid=0x409&culture=en-us&country=US ou bien si ce lien ne fonctionne pas, il faut se rendre sur cet autre lien et remplir un formulair. Ensuite, microsoft nous permetra graciseusement de télécharger l'ISO : https://info.microsoft.com/ww-landing-windows-server-2022.html

## Téléchargement de virtio

Afin de pouvoir attacher du matériel virtuel virtio, il faut télécharger cet ISO : `https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso` exactement comme à l'étape précédente pour Windows Server de 2022 et donnez lui comme nom `virtio.iso` pour le reconnaître facilement.

## Création de 2 VM avec Windows

Pour ce labo, il va faloir créer 2 VM une qui sera le **serveur **et l'autre qui sera le **client**.

1. Faites un clic droit sur `hyp-stu-341`, puis cliquez sur `create VM` afin de pourvoir créer la première VM qui sera la **VM serveur**

2. Dans `OS`, choisissez l'OS `Windows Server de 2022` que vous avez téléchargé dans l'étape précédente
<details>
  <summary>Image</summary>

![Screenshot_6](https://github.com/user-attachments/assets/52a0183e-f777-4140-8540-a73e32a57931)

</details>

3. Dans `Disks` séléctionnez le stockage `lvm` et faite en sorte de ne pas dépasser `50Go` de disque dur la VM
<details>
  <summary>Image</summary>

![Screenshot_3](https://github.com/user-attachments/assets/76d50427-f7f8-46bd-8b80-f32b59fcca13)

</details>

4. Dans `Network`, sélectionnez **vmbr0** pour le `Bridge`
<details>
  <summary>Image</summary>

![Screenshot_4](https://github.com/user-attachments/assets/fafd44fc-cfbc-41bc-8f27-1d0aa1a46574)

</details>
5. Refaites exactement les mêmes étapes pour créer la **VM client**, **MAIS** pour l'étape du `Network`, sélectionnez **vmbr1** comme `Bridge`

# Installation de Windows Serveur 2022

Pour l'installation de Windows Serveur, ce refere au wiki suivant : [Installation de Windows Server 2022](https://github.com/PatrycjaDrew/Administration-des-r-seaux/wiki/Installation-Windows-Serveur-2022)

*Note : Vous pouvez d'ore et déjà faire la même chose pour la machine windows client que nous utiliserons plus tard dans ce labo.*

# Setup de base de notre Windows Serveur 2022

## Connection Internet

Dans un premier temps, rendons nous dans les paramètres de notre serveur.

<details>
  <summary>Image</summary>

![18](https://github.com/user-attachments/assets/a53255e0-71d4-4c5f-b3de-33a2b4bf768e)

</details>

Ici, il censé apparaitre les paramètres réseaux de notre machine. Seulement il n'y a rien, cela veut dire que le pilote réseau n'est pas installé.

<details>
  <summary>Image</summary>

![19](https://github.com/user-attachments/assets/0ba7af92-ed12-4612-b171-cb01672c216c)

</details>

Nous nous rendons donc dans l'explorateur de fichier.

<details>
  <summary>Image</summary>

![20](https://github.com/user-attachments/assets/0f3b3f2f-8ff9-489d-959f-bc4bc60d634e)

</details>

Nous allons ensuite dans l'iso que nous avons attacher au moment de la création de la VM avec les driver Virtio et nous lancer l'exécutable en x64.

<details>
  <summary>Image</summary>

![21](https://github.com/user-attachments/assets/3200c2cf-30f1-40a4-9927-e130e875fc94)

</details>

L'interface d'installation se lance. Nous appuyons sur next.

<details>
  <summary>Image</summary>

![22](https://github.com/user-attachments/assets/f190859a-d462-4003-a323-4f717c9b58de)

</details>

Nous acceptons les conditions et passons à la suite.

<details>
  <summary>Image</summary>

![23](https://github.com/user-attachments/assets/ca8947fa-52df-419d-9920-cdd4c7e1e7cb)

</details>

Ici, nous avons un détail des drivers qui seront installé. Nous les souhaitons tous, nous passons à la suite.

<details>
  <summary>Image</summary>

![25](https://github.com/user-attachments/assets/48c1ad0f-a34d-47bb-a12d-05d48a92376d)

</details>

Nous pouvons maintenant lancer l'installation. 

<details>
  <summary>Image</summary>

![25](https://github.com/user-attachments/assets/32d5ce08-671a-46c7-b982-beeb8fad4041)

</details>

Après quelque minutes, l'installation est fini.

<details>
  <summary>Image</summary>

![26](https://github.com/user-attachments/assets/805faefb-622a-4ade-b91e-e87ac9049e59)

</details>

Nous pouvons rapidement observé qu'à présent, les paramètres ethenet apparaissent dans le menu. Nous pourrons en profiter pour cliquer dessus et paramètrer le réseau de notre machine.

<details>
  <summary>Image</summary>

![27](https://github.com/user-attachments/assets/3532d015-aee7-48f0-b407-131bcb389bc1)

</details>

Une fois la fenêtres des adaptateurs réseaux apparu, faites un clique droit et choisier de modifier les propriétés. 

<details>
  <summary>Image</summary>

![29](https://github.com/user-attachments/assets/249b5eee-38da-4bcc-86c5-aeb2c84a30ea)

</details>

Cherchons ensuite les paramètres ```Internet Protocole Version 4```.

<details>
  <summary>Image</summary>

![30](https://github.com/user-attachments/assets/aff0ce3a-c4b5-43b1-8b1a-4977554ff589)

</details>

Et ici, nous pourrons règler les paramètres réseaux et DNS. 

<details>
  <summary>Image</summary>

![31](https://github.com/user-attachments/assets/0c9a6256-ef82-4761-ad25-30d66f93a39b)

</details>

Une fois fait, une fenêtres apparaît. Cliquons sur OUI. Vu que c'est un serveur, on souhaite évidement qu'il soit visible.

<details>
  <summary>Image</summary>

![33](https://github.com/user-attachments/assets/fb011c05-84a7-460b-9171-428fd0b97bf5)

</details>

*Note : Cela ne veut pas dire qu'il à acc!s au Wifi*

Pour être sur d'avoir un accès à internet, nous allons donc aller dans l'invité de commande.

<details>
  <summary>Image</summary>

![34](https://github.com/user-attachments/assets/86578906-0523-42c1-bb8e-eedf3ce37e70)

</details>

Et nous tentons un ping vers Google. 

<details>
  <summary>Image</summary>

![36](https://github.com/user-attachments/assets/507fd8a3-db58-4877-8167-de8f95553845)

</details>

Et dans le dashboard, nous pouvons aussi voir l'adresse que l'on viens de configurer pour notre machine.

<details>
  <summary>Image</summary>

![37](https://github.com/user-attachments/assets/70e096fb-3eb3-4b21-86f3-8477a15a8638)

</details>

## Paramètres NTP

Tout d'abord, les paramètres NTP (Network Time Protocol) est, comme le nom l'indique, les paramètres lié au temps réglé sur la machine. 
Nous allons les réglers en commençant par se rendre su le dashboard et cliquer sur les paramètres de fuseau horraires.

<details>
  <summary>Image</summary>

![37 Bis](https://github.com/user-attachments/assets/ba6898b3-ac7e-4b07-ad48-8b0f15f468e1)

</details>

Dans cette fenêtre, nous allons changer le fuseau horraire.

<details>
  <summary>Image</summary>

![38](https://github.com/user-attachments/assets/b324a814-681c-4eed-9f2f-ab43b5ccdc19)

</details>

Nous cliquons ensuite sur la liste dérouante et choisisons le fuseau horraire souhaité.

<details>
  <summary>Image</summary>

![39](https://github.com/user-attachments/assets/57ce2584-fdc0-401d-82f9-cc32378a8486)

</details>

Il suffira de ensuite valider les paramètres et quitter les paramètres en validant les réglages.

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

Pour renommer notre machine, nous pouvons cliquer sur la partie dédié sur notre dashboard.

<details>
  <summary>Image</summary>

![41B](https://github.com/user-attachments/assets/10f94c29-cbc4-49e1-8439-c7de39954cf9)

</details>

Nous pouvons choisir une description mais cela ne sert à rien, il faut aller sur ```change```.

<details>
  <summary>Image</summary>

![42](https://github.com/user-attachments/assets/356c5f17-9a2a-4427-9266-8e616056bcde)

</details>

Nous choisissons un nom et pouvons ensuite cliquer sur ```OK```

<details>
  <summary>Image</summary>

![43](https://github.com/user-attachments/assets/bac376c9-fd65-4e62-b421-a345c95733be)

</details>

Un message apparait pour nous prevenir que nous devrons redémarrer pour que cela prennent effet. 

<details>
  <summary>Image</summary>

![44](https://github.com/user-attachments/assets/8b4eda86-69a5-4281-83ce-a033db093388)

</details>

Et enfin valider les paramètres.

<details>
  <summary>Image</summary>

![45](https://github.com/user-attachments/assets/7c6221d4-1e0f-4e81-aaf5-e727a8c001e6)

</details>

Et une fois avoir valider les paramètres. Un message apparait pour demander si nous souhaitons redémarrer maintenant. On peux faire ça. 

<details>
  <summary>Image</summary>

![46](https://github.com/user-attachments/assets/e8472338-553f-4699-91e8-826c4951333c)

</details>

# Création de notre Domain Contrôle (DC)

Un domain dontroller permet de géer les utilisateurs, les machines, les droits d'accès, d'attribiuer les GPO, etc. C'est un composant clé dans un réseau windows avec active directory. Pour créer notre DC nous allons faire comme ceci : 

<details>
  <summary>Image</summary>

![50](https://github.com/user-attachments/assets/553da74a-52e4-43a3-bdc6-ee847cd59c59)

</details>

Nous arrivons sur cette fenêtre. Nous pouvons suivre. 

<details>
  <summary>Image</summary>

![51](https://github.com/user-attachments/assets/e6cb7a70-5574-4214-b911-e5569ffb9e63)

</details>

Nous choissons notre type d'installation.

<details>
  <summary>Image</summary>

![52](https://github.com/user-attachments/assets/08653473-83b2-4c70-8a47-c1b492dd7844)

</details>

Nous choissons notre serveur (le seul) et continuons. 

<details>
  <summary>Image</summary>

![53](https://github.com/user-attachments/assets/f0a233f6-f3a6-42ae-baa8-c996fa5ce331)

</details>

Un message nous préviens que des requirements doivent êrtre installé, nous acceptons.

<details>
  <summary>Image</summary>

![54](https://github.com/user-attachments/assets/d0983bc5-6cdd-43f9-95e4-34007306bb4a)

</details>

Nous choisions les rôles que notre DC doit accomplir. 

<details>
  <summary>Image</summary>

![56](https://github.com/user-attachments/assets/82f14315-b5b3-40ce-8cf9-5941aae45c43)

</details>

Nous acceptons d'installer active directory. 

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

Une fois terminé, on peux fermer la fenêtre. 

<details>
  <summary>Image</summary>

![64](https://github.com/user-attachments/assets/d64b1012-152e-451f-ab11-8664be519985)

</details>

# Configuration Active Directory (AD)

Nous voulons maitenant configurer notre AD fraichement installé. Pour cela, nous nous rendons dans un premier temps sur notre dashboard. 

<details>
  <summary>Image</summary>

![65](https://github.com/user-attachments/assets/fbd2ab13-e7b3-4414-862e-cff5ae32c80f)

</details>

Nous souhaitons créer notre foret et nommer notre root domain.

<details>
  <summary>Image</summary>

![66](https://github.com/user-attachments/assets/12846950-0419-45dd-91c7-3ee677dacd46)

</details>

Nous nous assuront que nos deux options sont bien séléctionné et nous choissisons notre mot de passe pour notre DSRM.

<details>
  <summary>Image</summary>

![67](https://github.com/user-attachments/assets/a1f272f1-de73-4626-b526-e906b83c0de7)

</details>

Nous ne souhaitons pas de DNS delegations. Nous passons.

<details>
  <summary>Image</summary>

![68](https://github.com/user-attachments/assets/d9dee5f3-51ed-4e78-8ebc-6412d4d2033d)

</details>

Nous choisissons le nom de notre nom de domaine NetBios.

<details>
  <summary>Image</summary>

![69](https://github.com/user-attachments/assets/2a06259a-8028-4e90-aa80-13946e1a6d09)

</details>

Nous gardons les paramètres par défaut pour ici. 

<details>
  <summary>Image</summary>

![70](https://github.com/user-attachments/assets/97d88d7c-5553-4a60-9b63-a60528352cf8)

</details>

Nous confirmons la review.

<details>
  <summary>Image</summary>

![71](https://github.com/user-attachments/assets/06a0edaf-705c-4acf-a336-da28cf5c5107)

</details>

Et nous pouvons valider et lancer l'installation. 

<details>
  <summary>Image</summary>

![72](https://github.com/user-attachments/assets/d151eb17-5e9e-4065-8a83-5f4727ace525)

</details>

Et enfin, nous pouvons vérifier si tout fonctionne en faisant ces deux commandes : ```dcdiag``` (image1) et ```dcdiag /test:DNS``` (image2)

<details>
  <summary>Image</summary>

![73](https://github.com/user-attachments/assets/64a727be-1d84-4172-8b5a-896ff70e0151)

![73B](https://github.com/user-attachments/assets/0f8c6e0d-00da-4381-9e0d-fd9176e8f940)

</details>

A la fin de l'installation, le pc redémarre et nous pouvons voir que à présent, notre nom d'active directory se trouve sur l'écran de vérouillage de notre serveur. 

<details>
  <summary>Image</summary>

![74](https://github.com/user-attachments/assets/528fd074-ab2a-4958-b5c5-a1bdfea6202f)

</details>

# Questions
**1. A quoi correspond l’acronyme “fsmo” dans le cadre de ce cours ? Expliquez brièvement le concept associé.**

FSMO c'est à dire Flexible Single Master Operation, c'est un ensemble de rôles dans l'Active Directory qui sont de la responsabilité d'un contrôleur de domaine.

Il y a 5 rôles FSMO: 
1. Maître du schéma : 
2. Maître d'attribution des noms de domaines
3. Maître RID
4. Emulateur PDC
5. Maître d'infrastructure 

**2. Qu’est-ce qu’une GPO? A quoi ça sert?**

GPO ou Group Policy Object une methode qui permet de gérer et de configurer et de sécuriser un ensemble d'ordinateurs et l'environnement de travail des utilisateurs. Ils permettent de simplifier l'administration d'un réseau car ils permettent de gérer les configurations d'une manière centralisée et sur un grand nombre de machines.

Ca sert principalement à la gestion de paramètres de sécurités comme par exemple les mots de passes ou le verouillage de sessions, à l'installation de mises à jour automatiques de logiciels et à l'automatisation de certaines taches 


**3. Dans les User Groups, quelle est la différence entre un Security Group et un Distribution Group? Quels sont les scopes possible d’un Security Group et à quoi correspond chaque scope?**




