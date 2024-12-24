# Description Labo 

Dans ce laboratoire, nous déployons une solution de monitoring Libre NMS à l'aide de Docker. 

# Prérequis

Il suffit d'avoir une machine à monitoré. 

# Procédure



<details>
<summary><h2> Création et Installation de notre machine Debian </h2></summary>

Pour la création de notre VM, référé vous à ce wiki : [Creation VM](https://github.com/PatrycjaDrew/Administration-des-r-seaux/wiki/Creation-d'une-VM-sur-Proxmox)

Pour ce qui est de l'instalation de Debian, référé vous à ce wiki : [Installation Debian](https://github.com/PatrycjaDrew/Administration-des-r-seaux/wiki/Configuration-d'une-machine-linux-sur-proxmox)

</details>

<details>
<summary><h2> Installation des prérequis </h2></summary>

Pour les prérequis, il vous suffit d'installer Docker. Pour ce faire, nous allons dans un premier temps ajouter les repos officielle : 

```apt-get update
apt-get install ca-certificates curl
install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
chmod a+r /etc/apt/keyrings/docker.asc
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  tee /etc/apt/sources.list.d/docker.list > /dev/null
apt-get update
```

Une fois fait, nous pouvons installer docker et totu ce qu'il nous faut a l'éxécution de Docker : `apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y`

Nous pouvons vérifier si l'installation à correctment fonctionné en faisant ceci : `docker run hello-world`

</details>
<details>
<summary><h2> Ecriture et deploiement de notre Docker Compose </h2></summary>



</details>
<details>
<summary><h2> Configuration Web et ajout de machine </h2></summary>

</details>



<details>
<summary><h1> Source </h1></summary>

Voici les liens qui ont été utile à ce labo : 

[Docker](https://docs.docker.com/engine/install/debian/)
[LibreNMS Docker](https://docs.librenms.org/Installation/Docker/)

</details>