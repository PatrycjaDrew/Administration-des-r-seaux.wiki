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




