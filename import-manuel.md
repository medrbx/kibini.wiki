# Données entrées
Chaque mardi : 
* se connecter au serveur sous le user kibini,
* décharger les données entrées dans /home/kibini,
* lancer la commande :  
```$ perl /home/kibini/kibini_prod/bin/statdb_entrees.pl NOM_FICHIER_DONNEES```
* supprimer le fichier de données

# Données webkiosk
Chaque mardi : 
* se connecter au serveur sous le user kibini,
* décharger les données webkiosk dans /home/kibini, le fichier doit s'appeler "wk_users_logs_consommations.csv"
* lancer la commande :  
```$ perl /home/kibini/kibini_prod/bin/statdb_webkiosk.pl```  
* supprimer le fichier de données

# Données portail
Chaque mardi : 
* se connecter au serveur sous le user kibini,
* décharger les données portail dans /home/kibini, le fichier doit s'appeler "stat_web.csv"
* lancer la commande :  
```$ perl /home/kibini/kibini_prod/bin/statdb_web2.pl```  
* supprimer le fichier de données