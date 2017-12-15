# Données entrées
Chaque mardi : 
* se connecter au serveur sous le user kibini,
* décharger les données entrées dans /home/kibini,
* lancer la commande :  
```$ perl /home/kibini/kibini_prod/bin/statdb_entrees.pl NOM_FICHIER_DONNEES```
* supprimer le fichier de données

# Données webkiosk et wifi
Chaque mardi : 
* se connecter au serveur sous le user kibini,
* décharger les données webkiosk dans /home/kibini, les fichiers doivent s'appeler "wk_users_logs_consommations.csv" et "wk_web_wifi_logs.csv".
* lancer successivement les commandes :  
```
$ perl /home/kibini/kibini_prod/bin/statdb_webkiosk.pl
$ perl /home/kibini/kibini_prod/bin/statdb_wifi.pl
```  
* supprimer les fichiers de données

# Données portail
Chaque mardi : 
* se connecter au serveur sous le user kibini,
* décharger les données portail dans /home/kibini, le fichier doit s'appeler "stat_web.csv"
* lancer la commande :  
```$ perl /home/kibini/kibini_prod/bin/statdb_web2.pl```  
* supprimer le fichier de données