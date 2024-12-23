# Synthèse de certains concepts SNMP

## Qu'est ce que SNMP ?

SNMP (Simple Network Management Protocol) est un protocole utilisé pour surveiller et gérer des équipements réseau.

## Qu'est ce que le MIB ?
Le `MIB` (Management Information Base) est une base de données hiérarchique qui organise et décrit une certaine structure des informations sur un appareil.  
Ces données définissent les propriétés des objets gérés au sein d'un dispositif. Ces bases de données (car il peut y en avoir plusieurs) sont organisées de manière arborescente avec des `branches` qui représentent chacune une catégorie d'informations et qui sont elles-mêmes composées de `feuilles` qui représentent un paramètre spécifique.  
  
Les MIB contiennent des objets `Scalaire` et des objets `Tabulaire`.  
Un objet `scalaire` correspond à une seule valeur comme la température du CPU par exemple. Tandis ce qu'un objet `tabulaire` correspond à une table de valeurs associées à plusieurs instances, par exemple chaque ligne du tableau correspond à une interface réseau distincte.


## Qu'est ce qu'un OID ?
Un `OID` (Object Identifier) est un identifiant unique qui permet de localiser un objet précis dans la MIB. Cet identifiant est composé de plusieurs nombres séparés par des points formant ainsi un chemin unique dans la hiérarchie de la base de données MIB.  
Chacun des nombres composant un OID représente un niveau dans la hiérarchie, qui définit donc une catégorie.
  
Le rôle d'un `OID` est de permettre l'identification d'une variable spécifique d'un appareil compatible SNMP.  
Les gestionnaires SNMP (exemple LibreNMS) interrogent ces OID afin de récupérer des informations sur des périphériques d'un appareil et de pouvoir effectuer des actions dessus.  
Les OID peuvent avoir différents droit d'accès ce qui permet de les mettre en mode lecture seule ou bien en mode modifiable.


## Qu'est ce que les Chaines de Communauté SNMP (Community) ?
Afin d'assurer une certaine sécurité en matière d'accès aux données il faut régir des politiques de privilèges. Ces "règles" agissent un peu comme des mots de passe permettant l'accès ou non à des informations sur un appareil. Ces `Chaines de Communauté` sont utilisé dans SNMPv1 et SNMPv2c (elles ne sont plus utilisées par SNMPv3 car cette version bénéficie de techniques d'`Authentification` et de `Chiffrement` renforcé).  
Elles sont généralement soit de type `Read-Only` (`public`) ce qui veut dire que les données sont accessible uniquement en lecture, soit en `Read-Write` (`private`) ce qui signifie qu'elle autorise à la fois la lecture des données et la modification des paramètres de l'appareil.  
  
Le problème de ces Chaines de Communauté c'est qu'elles transitent en clair sur le réseau et sont donc facilement interceptables. C'est pourquoi il est recommandé de personnaliser les `Chaines de Comunnauté` en évitant d'utiliser celles par défaut (`public` et `private`) et en spécifiant les adresses IP de confiance pour réduire les risques.


## Qu'est ce que l'Authentification ?
Le rôle de l'`Authentification` sert à identifier l'auteur d'une requête et à déterminer sa légitimité. Cela nous garantit alors que seul les requêtes provenant d'appareils autorisés peuvent lire et modifier les paramètres d'un périphérique.  
  
Comme mentionné plus haut les version SNMPv1 et SNMPv2c utilisent des `Chaines de Communauté` pour gérer les accès, mais cette technique présente pas mal de failles. C'est pourquoi SNMPv3 à remplacer ces fameuses chaines par un autre système d'Authentification.  
Globalement ce système fonctionne sur le principe d'utilisateurs et de mots de passe chiffré avec des protocoles de hachage robuste comme `MD5` ou `SHA`.


## Quelles sont les apports de SNMPv3 ?
Les principales améliorations de SNMPv3 par rapport aux autres versions sont :  
  - L'`Authentification` (dont on vient de parler ci-dessus).
  - Le `Chiffrement` (mentionné au dessus également).
  - L'`Intégrité` des messages : permet une vérification du contenu du message afin de s'assurer qu'il n'a pas été altéré durant le transfert.
  - Un `Modèle de Sécurité basé sur l'Utilisateur` (`USM`) : cela permet une gestion fine des droits d'accès basés sur des utilisateurs spécifiques.
  - Une `Administration à Distance` des périphériques réseau.
  - Une Compatibilité avec les versions antérieures.
  
SNMPv3 est la version recommandée actuellement car elle est bien meilleure au niveau sécurité par rapport aux versions précédentes.

## Qu'est ce que les SNMP Traps ?
