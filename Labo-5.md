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

<details>
<summary><h3> Repo Debian </h3></summary>

Dans un premier temps, il faut vérifier su les repos debian sont installé correctement. Si non, suivre le troubleshouting [décrit ici](https://github.com/PatrycjaDrew/Administration-des-r-seaux/wiki/Labo-1#troubleshooting-d%C3%A9p%C3%B4ts-debian-)

</details>

<details>
<summary><h3> Réglage TimeZone </h3></summary>

Dans les futures étapes, nous allons devoir installé PHP. PHP utilise les réglages de notre système pour régler le fuseaux horraire. Pour éviter de devoir les réglers manuellement plus tard. Nous allons directement régler la bonne timezone. 

Pour cela, nous allons utiliser la commande suivante : ```timedatectl set-timezone Europe/Brussels```

![3](https://github.com/user-attachments/assets/03c20df3-f9c5-42f2-b394-489082d1719f)

</details>

<details>
<summary><h3> Installation des paquets requis </h3></summary>

Dans un premier temps, nous allons mettre à jour les paquets installé sur notre machine. Pour cela, nous lancons la commande ```apt update && apt upgrade -y```

![4](https://github.com/user-attachments/assets/4e15581e-2b01-4368-a71b-5ec996c53614)



</details>

</details>

</details>

<details>
<summary><h1> Sources </h1></summary>
Pour la réalisation de notre laboratoires, voici les sources qui nous ont été utiles. 

https://shape.host/resources/efficient-network-monitoring-installing-librenms-on-debian-11
https://www.linode.com/docs/guides/installing-librenms/
https://www.howtoforge.com/how-to-install-librenms-monitoring-tool-on-debian-11/
https://www.howtoforge.com/how-to-install-librenms-on-debian-11/
https://www.youtube.com/watch?v=NYN1S73ST5M
https://www.tecmint.com/install-librenms-debian/
https://community.librenms.org/t/looking-for-instructions-to-upgrade-debian-11-bullseye-os-and-librenms-v22-9-0-3-to-current-stable-version/23590
https://docs.librenms.org/Support/Example-Hardware-Setup/
https://docs.librenms.org/Installation/Installation-Debian-10-Nginx/
https://docs.librenms.org/Installation/Install-LibreNMS/
</details>