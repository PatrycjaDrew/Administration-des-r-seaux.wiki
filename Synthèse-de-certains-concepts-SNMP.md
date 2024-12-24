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
> Exemple d'un OID : `1.3.6.1.2.1.1.1`
  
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
Les `Traps` SNMP sont des notifications envoyées de manière asynchrone par des périphériques réseau (routeur, switch, serveurs,...) à un gestionnaire SNMP (un serveur comme LibreNMS par exemple). Ces messages sont envoyés lorsqu'un évènement spécifique "critique" survient (surutilisation du CPU ou de la mémoire, interface saturée,...).  
Contrairement aux autres requêtes SNMP qui sont générées par le serveur SNMP à destination des périphériques, ce sont les périphériques qui génère une requête contenant un message important.  

En ce qui concerne les types de `trap` SNMP il en existe 2 : 
  - `Traps génériques` : Il s'agit de traps bien prédéfinies dans le cadre d'SNMP. Elles couvrent des événements courants tels que le redémarrage d'un dispositif (`cold start`, `warm start`), la déconnexion ou la reconnexion d'une interface (`link down`, `link up`), ou encore une tentative d'authentification échouée.
  - `Traps spécifiques à l'entreprise` : Ce sont des notifications définies par les fabricants afin de signaler des évènements propres à leurs dispositifs.  
  
De manière générale avec les notifications de ce type cela permet une surveillance `proactive`, une `efficacité` réseau et une certaines `personnalisation`.

## Wireshark sur notre infrastructure
Pour donner un exemple des différentes requêtes effectuées par le Serveur LibreNMS mis en place sur notre infra nous allons vous détaillé quelques points important à notifier sur base de traces `Wireshark`.

### Première étape
Comme dit précédemment, le serveur de Gestion SNMP va effectuer des requêtes à intervalle régulier auprès des différents appareils à monitorer dans l'infrastructure. Pour se faire il va commencer par faire des requêtes **ICMP** (appelé plus communément `Ping` dans le jargon informatique) sur le port `161` afin de s'assurer de la bonne connectivité avec nos 2 Hyperviseurs qu'il surveille.  

<img width="704" alt="image" src="https://github.com/user-attachments/assets/4532671e-a0e8-4518-8ff0-4d83767f224c" />  
  
> Dans l'exemple ci-dessus nous avons :  
>  - `192.168.2.14` : c'est l'adresse IP de notre serveur LibreNMS
>  - `172.16.0.34` : c'est l'adresse IP de notre 1er Hyperviseur  
  
### Deuxième étape
Une fois cela fait, notre serveur peut alors entamer des requêtes **SNMP** afin de collecter les informations souhaitées tel que l'utilisation de la mémoire et du CPU etc.  
Pour se faire il va effectuer diverses requêtes tel que les suivantes : 
  - `get-request` : Ce type de requête est envoyée par le serveur **LibreNMS** à destination d'un ou plusieurs périphériques bien précis en interrogeant l'hyperviseur avec un message contenant l'OID du ou des périphériques concernés. Ce sont des requêtes faites pour des objets `Scalaire` se trouvant dans notre **MIB**. Ce qui signifie que ce type de requête peut mentionner plusieurs **OID** mais ceux-ci ne font pas partie de la même famille (ex: CPU, Temps d'utilisation, RAM,...).
  - `get-response` : Ce type de requête est la réponse de l'hyperviseur à la requête du serveur LibreNMS.
  -  `getBulkRequest` : Ce type de requête généré par le serveur de **Gestion SNMP** sert à récupéré des informations sur plusieurs périphériques en une seule requête. Ce type de requête est généralement fait pour des objets `Tabulaire` de notre **MIB**. Ce qui signifie qu'il mentionne une famille de périphérique en mentionnant un **OID parent** qui désigne une table contenant les **OIDs** de plusieurs périphériques de même famille (**ex:** plusieurs interfaces réseaux ont un **OID différent** mais font parties de la **même famille** et donc font partie d'un **tableau** dans la **MIB**).

<img width="1035" alt="image" src="https://github.com/user-attachments/assets/5075d7c0-c964-426e-8aea-7efaf7ed4a25" />  
  
> On peut remarquer ici chacun des OID mentionné.  
> Exemple : `1.3.6.1.2.1.6.5.0` qui est le premier OID demandé dans la première requête sur l'image.  
  
### Pour terminer
Le serveur **LibreNMS** va effectuer ces requêtes à intervalles réguliers et lorsqu'une valeur reçue est anormale ou bien qu'un périphérique envoie une requête SNMP Traps alors le serveur entreprends des mesures et des actions pour palier au problème.  
Ces actions peuvent être définies manuellement (actions personnalisée face à un évènement bien spécifique) ou bien cela peut-être des actions par défaut déjà définies dans la configuration du **Serveur**.

## Bibliographie
- https://www.dpstele.com/blog/understand-master-snmp-mib-oid.php  
- https://www.paessler.com/it-explained/snmp-mibs-and-oids-an-overview  
- https://kgrall.wordpress.com/2017/12/14/supervision-reseau-librenms/  
- https://bestmonitoringtools.com/what-is-snmp-protocol-learn-step-by-step-manager-agent-mib-oid/  
- https://blog.domotz.com/product-bytes/snmp-community-strings/  
- https://www.blackhillsinfosec.com/snmp-strings-attached/  
- https://www.rapid7.com/blog/post/2016/01/27/simple-network-management-protocol-snmp-best-practices/  
- https://www.cisco.com/c/en/us/support/docs/ip/simple-network-management-protocol-snmp/7282-12.html  
- https://en.wikipedia.org/wiki/Simple_Network_Management_Protocol  
- https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/snmp/configuration/xe-3se/5700/snmp-xe-3se-5700-book/nm-snmp-snmpv3.pdf  
- https://www.netreo.com/blog/snmp-traps-definition-types-examples-best-practices/  
- https://www.dpstele.com/snmp/trap-basics.php  
- https://docs.opennms.com/horizon/30/operation/events/sources/snmp-traps.html  
- https://www.ninjaone.com/it-hub/it-service-management/what-is-an-snmp-trap/  