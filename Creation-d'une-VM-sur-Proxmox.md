# Créer des `VMs` dans notre Proxmox : 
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