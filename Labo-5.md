---

**Auteurs :** De Henau Dudley, Drewnowska Patrycja, Detilleux Bruno

**Date de rédaction :** 24/11/2024

---

# Description Labo

Dans ce laboratoire, nous verrons les procédures de déploiement d'un serveur de monitoring basé sur LibreNMS. 

# Prérequis

Pour ce laboratoire. Le labo 2 avec les deux machines serveurs doivent être terminé et fonctionnel. Sans ça, nous n'aurons rien a monitoré.

<details>
  <summary><h1> Déploiement LibreNMS </h1></summary>
<details>
<summary><h2> Installation et configuration de notre machine Debian </h2></summary>

Pour la procédure de création de la VM sur notre proxmox, le tutoriel se trouve ici : [Procédure création VM proxmox](https://github.com/PatrycjaDrew/Administration-des-r-seaux/wiki/Creation-d'une-VM-sur-Proxmox)

Pour ce qui est de la configuration de notre machine Debian, vous pouvez vous rendre ici : [Configuration Debian](https://github.com/PatrycjaDrew/Administration-des-r-seaux/wiki/Configuration-d'une-machine-linux-sur-proxmox)

</details>

<details>
<summary><h2> Réglages par défauts </h2></summary>

Dans un premier temps, il va faloir mettre à jour nos paquets. Cependant, en nous rendant dans notre liste de repo présent sur la machine, celle-ci est anormalement vide.
*Note : la list des paquets se trouve dans le répertoire suivant ```/etc/apt/sources.list```*

![1](https://github.com/user-attachments/assets/82ba0b97-8e0e-4435-b9fb-e20fa14850d7)

Seul le cdrom virtuel connecté à notre machine est visible. Nous en avons pas besoin. Nous le supprimons et rajoutons la liste des repos générique de ubuntu. 
<code>
deb http://deb.debian.org/debian bookworm main contrib non-free
deb http://security.debian.org/debian-security bookworm-security main contrib non-free
deb http://deb.debian.org/debian bookworm-updates main contrib non-free
</code>

![2](https://github.com/user-attachments/assets/08fca422-b9ec-427a-aefe-7e4765fde49c)

</details>

</details>

##