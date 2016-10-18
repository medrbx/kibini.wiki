# Installation et paramétrage d'Elasticsearch
# Index
## Prêts
L'index "prets" est alimenté quotidiennement par [scripts/es_prets.pl](https://github.com/medrbx/kibini/blob/master/scripts/es_prets.pl) .  
Voir le [mapping](Mappings-Elasticsearch#prets) de l'index.  

## Réservations
L'index "reservations" est alimenté quotidiennement par [scripts/es_reservations.pl](https://github.com/medrbx/kibini/blob/master/scripts/es_reservations.pl) .  
Voir le [mapping](Mappings-Elasticsearch#reservations) de l'index. 
 
## RFID
L'index "rfid" est alimenté quotidiennement par [scripts/es_rfid.pl](https://github.com/medrbx/kibini/blob/master/scripts/es_rfid.pl) .  
Voir le [mapping](Mappings-Elasticsearch#rfid) de l'index.  

## Entrées
L'index "entrees" est alimenté chaque mardi soir par [scripts/es_entrees.pl](https://github.com/medrbx/kibini/blob/master/scripts/es_entrees.pl) .  
Voir le [mapping](Mappings-Elasticsearch#entrees) de l'index.  

## Webkiosk
L'index "webkiosk" est alimenté chaque mardi soir par [scripts/es_webkiosk.pl](https://github.com/medrbx/kibini/blob/master/scripts/es_webkiosk.pl) .  
Voir le [mapping](Mappings-Elasticsearch#webkiosk) de l'index.  

## Adhérents
L'index "adherents" est recréé chaque mardi soir par [scripts/es_borrowers.pl](https://github.com/medrbx/kibini/blob/master/scripts/es_borrowers.pl) .  
Il ne comprend que les adhérents dont la carte est valide.  
Voir le [mapping](Mappings-Elasticsearch#adherents) de l'index.  

## Exemplaires
L'index "items" (i.e. exemplaires) est recréé chaque dimanche par [scripts/es_items.pl](https://github.com/medrbx/kibini/blob/master/scripts/es_items.pl) .  
Voir le [mapping](Mappings-Elasticsearch#items) de l'index.  

# Lancement des scripts
Le lancement des scripts d'indexation s'effectue via [[crontab]].