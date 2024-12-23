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
