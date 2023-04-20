# Intro

L'on peut monitorer un peu tout avec tout type de matériel / protocoles. La température de votre chauffe-eau, la consommation électrique de votre TV, l'humidité de votre maison, ect...
Comment fait-on ?
Grossièrement; il faut un appareil qui va faire la captation, et des outils qui vont réceptionner les données.

Il faut faire attention aux appareils car tous n'ont pas la norme UE/CE. Dans le cas de disjoncteur par exemple ça peut être dangereux.
Il faut aussi prêter attention aux protocoles utilisés. Car bon nombres sont propriétaires et les fabriquants usent et abuses de solution cloud afin de récolter eux aussi les données pour les revendres...

Les données c'est aussi du business.

## Lexique
vous retrouvez souvent les termes : metrics, data, stats, sensor, capteur ect...
:TODO: expliquer

# Questions à se poser avant de démarrer
## Vos réels besoins et se que vous voulez en faire ? 
Suivant le type de data que vous voulez récolter, sachez qu'il faudra faire le trie et les vérifier avant de les stocker. Car en récupérrant les données brutes sur une 50ènes d'appareils vous pouvez monter jusqu'à 100ènes de giga pour rien en une semaine...

Prenons l'exemple d'une prise connectée standard, elle va vous fournir par defaut : 
- la puissance actuelle
- la consommation mensuelle
- le bouton on/off
- la surchauffe
- le temps d'utilisation
- ect...
Si c'est la maitrise énergétique qu'il vous faut vous pouvez garder que : la puissance actuelle.
Car récolter les données de la puissance actuelle X un intervalle X une période = une donnée représentative.


## Comment votre infrastructure électrique est-elle structurée ?
Ca peut paraitre tout bête mais cela va vous permettre de mieux gérer vos départements, postes, ect...
> Segmenter les lieux

Les données peuvent être recueillit :
- De manière individuel.
- Par groupe ou ilots.
- Par salles _(à condition que ce soit séparer sur le tableau électrique)_

Si une salle est dédiée à un département, avec 5 postes de travail et quelques lampes de bureau. Il sera plus simple de récupérer les informations depuis le tableau electrique que d'investir dans 5 prises connectées.

Si vous pratiquez le flex-office, il faut être rigoureux sur la mise en place des dispositifs.

## Combien de temps avez-vous à y consacrer ?

Le temps et le cout vont dépendre de vos ambitions, des données récoltées, de la taille de votre studio.
A moins de connaitre une entreprise spécialisée, 3/4 du temps ça va glisser sur les IT ou la Tech.
Même si la mise en place peu prendre quelques semaines avec des personnes qui maitrise le sujet, il faut garder en tête qu'il faut aussi le maintient et le support des services.

Si vous pratiquez le flex-office ça rend la tâche plus compliquée à monitorer.

## Quel materiel, Quel cout ?

Tout va dépendre de votre infrastructure et de votre méthodologie. Mais partons d'un exemple avec des prises connectées.
- Vous devrez possédez au temps de prises que de postes de travail.
- Un serveur qui va stocker les données et héberger les services et virtualisation.


# Comment ça fonctionne ?

## Protcole 
Un dispotif connecté est munie de plusieurs capteurs et permettent de récolter les données.
Ces données sont récupérables via plusieurs protocoles : 
- Zigbee
- Z-Wave
- RFX
- Enocean
- Edisio
- Rest Http
- Wifi
- SNMP
- Bluetooth
- Matter

La ou il faut faire attention c'est sur les dispositifs wifi, car il faut une connexion à un cloud propriétaire pour récolter les données...ce que l'on veut éviter.
Je ne vais pas faire le tour de tous mais retenez que c'est le protocole et maillage **Zigbee** qui remporte. C'est un protocole de haut niveau permettant la communication d'équipements équipés de petits émetteurs radios à faible consommation. Cette technologie a pour but la communication **à courtes distances** (10m max), telle que le propose déjà la technologie Bluetooth, tout en étant moins chère et plus simple.

```mermaid
flowchart LR
A(Appareil connecté) --> B(Recepteur)
B --> C[Platforme de contôle]
C --> D(Base de donnée)
D --> E(Monitoring)
```

## Services
### Platforme de récupération
- Home-assistant
- Influxdb-telegraph

### Adapteur de réception
- mqtt2zigbee
- mqtt

### Base de donnée
- Influxdb

### Monitoring
- Grafana