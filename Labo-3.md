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

![image](https://github.com/user-attachments/assets/dde8e473-c5ea-4d24-bb0c-689d09b9b0ee)

2. Il faut ensuite aller dans le `Datacenter` et puis dans `Storage` et y créer un `Directory`.

![image](https://github.com/user-attachments/assets/45782057-5b7e-423c-88dd-eaa54e284ce9)

![image](https://github.com/user-attachments/assets/388f9abe-19bc-4216-9a6c-e10e773e70a5)

# Installation de Windows

## Installation de Windows Server

Avant d'installer Windows sur les machine virtuelles il faut d'abord installer l'OS sur la machine. Pour faire cela, il faut installer un `Windows Server`. 

1. Pour installer le `Windows Server` il faut se rendre dans `Storage`, `ISO (hyp-stu-341)`, `ISO images` et dans cette page on va devoir cliquer sur `Download from URL`.

![image](https://github.com/user-attachments/assets/a354b17a-3c07-4a93-9932-bb475d68580a)

2. Ici on va devoir installer le `Windows Server de 2022` et on peut faire cela en utilisant ce lien : https://go.microsoft.com/fwlink/p/?LinkID=2195280&clcid=0x409&culture=en-us&country=US ou bien si ce lien ne fonctionne pas, il faut se rendre sur cet autre lien et remplir un formulair : https://info.microsoft.com/ww-landing-windows-server-2022.html


