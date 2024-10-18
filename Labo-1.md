---

**Date :** 17 octobre 2024

**Auteurs :** De Henau Dudley, Drewnowska Patrycja, Detilleux Bruno

---
Pour résumer on a : 
    Le serveur du prof --> hyperviseur03 Proxmox --> hyperviseur Proxmox créer par nous --> dans ce Proxmox on installe des VMs et notre infra réseau (qui contient aussi un Jump pour pouvoir avoir accès à Proxmox et qui sera remplacé par notre Firewall pfSense à terme).

Procédure : 
Aller sur le site 'https://hyp-03.lssystem.be/' et se connecter avec notre identifiant et notre mot de passe définis.
Aller sur la machine 'hyp-03' et cliquer sur la VM '4341 ...', la démarrer et installer Proxmox.
On choisit le disque de 8Go
On remplis les champs nécessaire tel que Password, country etc
Remplir les champs pour le réseau.

Après l'installation du Proxmox on va se connecter au Jump via une connexion RDP (Bureau à Distance de Windows) login (stu34) et mdp (premier mdp par défaut donner par le prof)
On va sur le navigateur web et on va sur notre machine installée (donc adresse ip de notre Proxmox qu'on vient d'installer et configurer)
Puis on se connecte avec user par défaut (root) et mdp définis lors de l'installation (Il faut selectionner le realm 'Linux' et ATTENTION au clavier en QWERTY).
Selectionner l'hyperviseur et créer 2 Linux bridges.
Ensuite on créer les disque ZFS.
Puis on télécharge une image Linux/Debian pour pouvoir créer nos VMs.

Ensuite on créer nos 3 VMs : 
    Pour chaque VM après leur création on précise le réseau.