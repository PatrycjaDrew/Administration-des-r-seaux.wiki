# Installation de Debian sur nos VMs : 
   - Cliquez sur votre VM créée et allez dans l'onglet `Console` --> `Start now` : 
   - Ensuite commencez l'installation en sélectionnant `Graphical Install` et suivez la procédure (Vous pouvez choisir les paramètres que vous voulez pour la VM ou bien mettre les mêmes que nous)
   - Choisissez la langue, le pays et le clavier que vous voulez
   - L'installeur nous dit que la résolution DHCP à échoué et nous propose de configurer le réseau nous même : 

<img width="671" alt="image" src="https://github.com/user-attachments/assets/3873cfd4-b540-4f9a-950b-95f60c51d860">

   - Indiquez l'adresse IP que vous voulez attribuer à notre VM : 

<img width="673" alt="image" src="https://github.com/user-attachments/assets/043cbb1f-b307-41ca-a969-507ffd4eb643">

   - Indiquez la passerelle par défaut qui est votre VM Routeur : 

<img width="673" alt="image" src="https://github.com/user-attachments/assets/31df6275-d8cd-4917-8a9d-a032a2b8fbc1">

   - Indiquez le serveur de noms : 

<img width="671" alt="image" src="https://github.com/user-attachments/assets/04fd4cac-af3a-4b64-90da-3359525d2137">

   - Indiquez ensuite le nom de la machine qui est un mot unique et qui identifie le système dans le réseau
   - Indiquez ensuite le nom de domaine (dans notre cas `formation.lab`) : 

<img width="671" alt="image" src="https://github.com/user-attachments/assets/86fb9f08-b382-4161-bb35-7634f64a23f4">

   - Créez le mot de passe du "Superutilisateur", le nom complet du nouvel utilisateur, l'identifiant et le mot de passe de celui-ci
   - Pour le partitionnement des disques choisissez `Assisté - utiliser un disque entier` : 

<img width="670" alt="image" src="https://github.com/user-attachments/assets/1dc33ceb-b0b7-4a26-8839-ff7bc2414f50">

   - Ensuite vous sélectionnez le disque, vous choisissez l'option `Tout dans une seule partition (recommandé pour les débutants)` et puis vous appliquez les changements
   - Il va alors effectuer l'installation et puis vous demandez si il faut analyser d'autres supports, vous cliquez sur "**Non**"
   - Pour la configuration des gestions de paquets : 
      - Il va vous proposer de trouver un miroir de l'archive Debian, sur les VMs non connectées au réseau `vmbr0` (qui est le réseau connecté à internet) il ne sera pas possible de mentionner des archives.
      - Laissez par défaut et cliquez sur "**continuer**".
      - Arrivez à la page de sélection de l'environnement de bureau laissez également tout par défaut ! 
      - L'étape crucial est l'installation du GRUB ! Dites "**OUI**" pour l'installer !
      - Choisissez ensuite votre disque sur lequel l'installer : 

<img width="671" alt="image" src="https://github.com/user-attachments/assets/fa5a9847-0030-4279-9aa7-f262d25af39c">
 
   - Lorsque votre VM est installée, démarrez là et connectez vous avec vos identifiants définit lors de l'installation
   - Ensuite mettez les configs que vous voulez ;)