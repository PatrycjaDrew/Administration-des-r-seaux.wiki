# RID Master c'est quoi

Le RID Master (Relative Identifier Master) est l'un des cinq rôles FSMO (Flexible Single Master Operation) dans un domaine Active Directory de Microsoft Windows. Son rôle principal est d'attribuer des RID (Relative Identifiers) aux contrôleurs de domaine pour la création d'objets tels que les utilisateurs, groupes et ordinateurs.

📌 Fonctionnement du RID Master :
Chaque contrôleur de domaine crée des objets et leur attribue un Security Identifier (SID) unique.
Un SID est composé de :
Un SID de domaine (identique pour tous les objets du domaine).
Un RID unique, qui est ajouté au SID de domaine.
Le RID Master gère un pool de RID et les distribue aux autres contrôleurs de domaine.
Lorsque le pool d’un contrôleur de domaine est épuisé, il demande un nouveau lot au RID Master.
🖥 Pourquoi est-il important ?
Il garantit que chaque objet a un SID unique dans le domaine.
Sans le RID Master, les contrôleurs de domaine ne pourraient plus créer de nouveaux objets une fois leurs pools de RID épuisés.
⚠ Que se passe-t-il si le RID Master tombe en panne ?
Tant que les contrôleurs de domaine ont des RID en réserve, tout fonctionne normalement.
Si tous les RID sont consommés et que le RID Master est indisponible, plus aucun nouvel objet ne peut être créé.
Il est alors nécessaire de transférer ou de saisir le rôle FSMO à un autre contrôleur de domaine.
🔄 Commande pour identifier le RID Master :
graphql
Copier
netdom query fsmo
Ou dans la console Active Directory Users and Computers (dsa.msc) :

Clic droit sur le domaine → Operations Masters → Onglet RID.
Tu veux plus de détails sur la gestion ou le transfert du rôle ? 😊



#  A quoi sert le PDC ?




Le PDC Emulator (Primary Domain Controller Emulator) est l’un des cinq rôles FSMO (Flexible Single Master Operations) dans Active Directory. C'est l'un des rôles les plus critiques, car il joue plusieurs fonctions essentielles pour la gestion du domaine.

🔹 Fonctions principales du PDC Emulator :
1️⃣ Gestion des mots de passe et authentification
Il est le référent pour les changements de mot de passe dans le domaine.
Si un utilisateur modifie son mot de passe sur un autre contrôleur de domaine, cette modification est immédiatement répliquée au PDC Emulator.
Si un utilisateur essaie de se connecter avec un mot de passe incorrect, un contrôleur de domaine peut interroger le PDC Emulator pour vérifier s’il y a eu une modification récente.
2️⃣ Synchronisation de l'heure (NTP)
Il est le maître du temps dans le domaine.
Il synchronise l’heure avec une source externe (comme un serveur NTP) et diffuse cette heure aux autres contrôleurs de domaine et aux clients du domaine.
Une heure correcte est critique pour Kerberos et l’authentification réseau.
3️⃣ Compatibilité avec les anciens domaines NT4
Si des serveurs Windows NT 4.0 sont présents, le PDC Emulator agit comme un Primary Domain Controller pour assurer la compatibilité.
4️⃣ Gestion des stratégies de groupe (GPO)
Les modifications des stratégies de groupe (GPO) sont d'abord appliquées sur le PDC Emulator avant d’être répliquées sur les autres contrôleurs de domaine.
5️⃣ Priorité pour certaines opérations critiques
Certains outils et processus (comme la réinitialisation de mot de passe) préfèrent contacter le PDC Emulator en priorité.
⚠ Que se passe-t-il si le PDC Emulator tombe en panne ?
❌ Problèmes de connexion : Les changements de mots de passe peuvent ne pas être pris en compte immédiatement.
❌ Désynchronisation de l'heure : Les clients peuvent avoir des erreurs Kerberos si leur horloge n'est plus alignée.
❌ Difficultés avec les GPO : Des retards ou des erreurs dans l’application des stratégies peuvent apparaître.
💡 Solution : Si le PDC Emulator est en panne, il faut transférer ou saisir son rôle sur un autre contrôleur de domaine.

🔄 Commande pour identifier le PDC Emulator :
graphql
Copier
netdom query fsmo
Ou dans la console Active Directory Users and Computers (dsa.msc) :

Clic droit sur le domaine → Operations Masters → Onglet PDC.
Tu veux savoir comment transférer ce rôle en cas de panne ? 😊






# Changer RID et PDC : 


<img width="1139" alt="image" src="https://github.com/user-attachments/assets/c2820adb-8830-40cb-85ec-86bca9bebab6" />


<img width="1139" alt="image" src="https://github.com/user-attachments/assets/e345210f-73c0-4e9f-a4e7-534bb286b23e" />



<img width="1139" alt="image" src="https://github.com/user-attachments/assets/8a061886-d710-4a1d-93e4-6ee022cedcd8" />






ip 

<img width="1139" alt="image" src="https://github.com/user-attachments/assets/1af02951-e9b6-4bb4-8c5a-2f4009bca86d" />






1. RID Master (Relative ID Master)
Le RID Master est un des cinq rôles FSMO (Flexible Single Master Operation) dans un domaine Active Directory (AD). Il est responsable de l'attribution des RID (Relative Identifiers) aux contrôleurs de domaine (DC).
Chaque objet dans AD a un SID (Security Identifier) unique, composé de :

L'ID du domaine
Un RID unique (attribué par le RID Master)
📌 Rôle du RID Master :

Il s'assure que chaque DC reçoit un pool de RID pour générer des SID uniques.
Un seul DC dans un domaine Active Directory peut être le RID Master.
2. PDC (Primary Domain Controller) Emulator
Le PDC Emulator est un autre rôle FSMO critique, qui assure la compatibilité avec les anciens systèmes et gère des fonctions sensibles au temps.

📌 Rôle du PDC Emulator :

Gère les mises à jour des mots de passe : Si un utilisateur change son mot de passe, c’est le PDC qui le gère immédiatement.
Synchronisation de l'heure : Il est la source de temps principale pour tous les contrôleurs du domaine.
Compatibilité NT4.0 : Pour les anciens clients Windows NT, il se comporte comme un PDC traditionnel.
Gestion des verrous sur les comptes : Il applique les stratégies de verrouillage de compte en cas de tentatives de connexion échouées.
👉 Résumé :

RID Master : Gère l'attribution des identifiants uniques pour les objets AD.
PDC Emulator : Gère la synchronisation des mots de passe, l'heure et la compatibilité avec les anciens systèmes.
Ces deux rôles sont essentiels pour le bon fonctionnement d'un domaine Active Directory.

