---

**Auteurs :** De Henau Dudley, Drewnowska Patrycja, Detilleux Bruno

**Date de rédaction :** 16/12/2024

---

# Installation Windows Server 2022

## Réglages Région

La première chose que l'on voit au lancement de notre machine Windows est les paramètres clavier.

![1](https://github.com/user-attachments/assets/20ddd6d5-dc91-4bf7-bc87-13c59a673194)

Ici, nous choisirons les paramètres suivants :

![2](https://github.com/user-attachments/assets/adb46475-fead-415f-b01c-c0472541d405)

## Choix Version

Dans un premier temps, nous allons lancer l'installation.

![3](https://github.com/user-attachments/assets/175e5c1a-6a05-40a8-802c-e38b9723dde6)

On va choisir la version de Windows en standard et avec un environnement de bureau. Cela sera plus agréable.

![4](https://github.com/user-attachments/assets/7c37cf69-21ee-4e84-bd58-f261c6926ed9)

Nous acceptons ensuite les conditions d'utilisation.

![5](https://github.com/user-attachments/assets/3783af3e-b579-46a6-964a-b2ef60eff55b)

## Setup installation

Pour les paramètres d'installation, nous choisissons "Custom" étant donné que notre machine n'existe pas encore.

![6](https://github.com/user-attachments/assets/758fdf5a-61e2-4739-b0d3-2237c9968aa3)

Au moment de choisir le disque sur lequel faire l'installation, aucun disque n'est présent. C'est normal, les drivers ne sont pas encore installés. Pour ce faire, nous allons les installer. Cliquons sur "Load driver".

![7](https://github.com/user-attachments/assets/02c26c1e-533e-41c6-9710-8a8d828a94e5)

Un message nous décrit comment installer un driver, cliquez juste sur "OK".

![8](https://github.com/user-attachments/assets/23e3fa5e-62d4-4cab-a128-669aa1d32558)

Et maintenant, on va choisir le disque correspondant à l'ISO que nous avons monté au moment de la création de la VM sur Proxmox.

![9](https://github.com/user-attachments/assets/33219acf-fce8-43d8-b20f-1c5597472b8f)

Une liste de drivers apparaît. Ici, il est préférable de tous les installer. Pour ce faire, cliquez sur le premier et lancez la commande ```Win + Shift + Down```. Cela aura pour effet de tous les sélectionner.

![11](https://github.com/user-attachments/assets/589553ae-2f52-4844-bce6-2576a4cd07cd)

Cliquez sur "Next" et voilà que l'installation des drivers se lance.

![12](https://github.com/user-attachments/assets/69ce6b74-ead5-4f0d-9056-3eac1768b329)

Une fois ceci fini, nous voyons maintenant notre disque. Sélectionnez-le et passez à la suite.

![13](https://github.com/user-attachments/assets/bf497b07-d239-43e0-9784-0a6c32f26817)

L'installation sur le disque commence.

![14](https://github.com/user-attachments/assets/58749883-f274-4565-a241-fefb3885334f)

Et une fois terminé, le PC redémarrera par lui-même.

![15](https://github.com/user-attachments/assets/f742b142-ce83-468d-a8c2-9a945d4eb25c)

## Initiation de la machine

Voilà votre Windows Server installé. Au lancement, il vous demandera de choisir un mot de passe administrateur. Une fois fait, vous arriverez sur l'écran de verrouillage. Pour faire un ```Win+Alt+Del``` sur Proxmox, il vous suffira de faire ceci :

![1000](https://github.com/user-attachments/assets/e8e98f34-f8d9-4725-ad5d-467a808301dc)

Entrez votre mot de passe administrateur et vous voilà devant le dashboard de Windows Server 2022.

![17](https://github.com/user-attachments/assets/5a0e452e-9ae5-4662-9238-af17e1558f6c)

Félicitations, vous avez fini l'installation de Windows Server 2022.

