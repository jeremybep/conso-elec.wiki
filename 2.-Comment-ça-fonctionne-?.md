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