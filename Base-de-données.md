# Tables
# Scripts d'alimentation
## Données en provenance de Koha
### Pré-requis : disposer d'une base miroir de la base Koha de production
Sur la même instance MySQL que statdb, on dispose d'une copie de la base Koha de production, appelée koha_prod.  
Cette copie est mise à jour chaque nuit, via [bin/statdb_load_koha_prod.pl](https://github.com/medrbx/kibini/blob/master/bin/statdb_load_koha_prod.pl) .  
Attention : cela implique en parallèle la mise ne place d'un dump quotidien sur le serveur koha de production.  

### Import des prêts et retours dans statdb.stat_issues
La table statdb.stat_issues est utilisée pour archiver l'ensemble des prêts effectués.
Chaque jour, on importe dans statdb les prêts et retours de la veille, après enrichissement sur les données lecteurs et bibliographiques.  
Voir [bin/statdb_issues.pl](https://github.com/medrbx/kibini/blob/master/bin/statdb_issues.pl) .  

### Import des réservations dans statdb.stat_reserves  
La table statdb.stat_reserves est utilisée pour archiver l'ensemble des réservations effectuées.  
Chaque jour, on importe dans statdb les réservations de la veille, après enrichissement sur les données lecteurs et bibliographiques.  
Voir [bin/statdb_reserves.pl](https://github.com/medrbx/kibini/blob/master/bin/statdb_reserves.pl) .  

### Import des données concernant les exemplaires dans statdb.stat_docentrees et statdb.stat_docex
Les tables statdb.stat_docentrees et statdb.stat_docex permettent d'effectuer des statistiques sur le circuit du document.  
Elles sont alimentées chaque mardi.
Voir [bin/statdb_items_borrowers.pl](https://github.com/medrbx/kibini/blob/master/bin/statdb_items_borrowers.pl) .  

### Import des données concernant les adhérents dans statdb.stat_borrowers
La table statdb.stat_borrowers a pour but de conserver des données anonymisées sur les adhérents.  
Elle est alimentée chaque mardi.
Voir [bin/statdb_items_borrowers.pl](https://github.com/medrbx/kibini/blob/master/bin/statdb_items_borrowers.pl) .  

## Données en provenance de Webkiosk
### Import des statistiques de connexions Webkiosk dans statdb.stat_webkiosk
La table statdb.stat_webkiosk est utilisée pour archiver les statistiques fournies par webkiosk.  Attention, les connexions sont wi-fi n'en font pas partie.  
Ces données sont importées par [[import manuel]] chaque mardi.  
Voir [bin/statdb_webkiosk.pl](https://github.com/medrbx/kibini/blob/master/bin/statdb_webkiosk.pl) . 

### Import des statistiques d'usage du wifi dans statdb.stat_wifi
La table statdb.stat_wifi est utilisée pour archiver les statistiques d'utilisation du wifi fournies par webkiosk.   
Ces données sont importées par [[import manuel]] chaque mardi.  
Voir [bin/statdb_wifi.pl](https://github.com/medrbx/kibini/blob/master/bin/statdb_wifi.pl) . 

## Données en provenance des bornes RFID
### Import des statistiques d'usage des bornes RFID dans statdb.stat_nedap  
La table statdb.stat_nedap est utilisée pour archiver les statistiques fournies par les bornes RFID.  
La table statdb.stat_nedap_borne permet de situer chaque borne en fonction des étages et espaces.
Ces données sont importées chaque jour, de manière automatique, via un script qui va interroger l'outil librixonline.  
Voir [bin/statdb_nedap.pl](https://github.com/medrbx/kibini/blob/master/bin/statdb_nedap.pl) . 

## Données en provenance du compteur d'entrées
### Import des statistiques d'entrées dans statdb.stat_entrees
La table statdb.stat_entrees est utilisée pour archiver les statistiques fournies par l'outil de comptage opteio.  
Ces données sont importées par [[import manuel]] chaque mardi.  
Voir [bin/statdb_entrees.pl](https://github.com/medrbx/kibini/blob/master/bin/statdb_entrees.pl) . 

## Données en provenance du portail 
### Import des statistiques d'entrées dans statdb.stat_web2
La table statdb.stat_web2 est utilisée pour archiver les statistiques fournies par l'outil Piwik.  
Ces données sont importées par [[import manuel]] chaque mardi.  
Voir [bin/statdb_web2.pl](https://github.com/medrbx/kibini/blob/master/bin/statdb_web2.pl) . 

# Lancement des scripts
Le lancement des scripts d'alimentation de la base de données s'effectue via crontab, chaque matin à 1h, et le fichier de lancement [bin/crontab_lanceur.sh](https://github.com/medrbx/kibini/blob/master/bin/crontab_lanceur.sh).