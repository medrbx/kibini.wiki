Une copie du fichier de crontab se trouve dans [scripts/crontab.kibini](https://github.com/Rbeax/kibini/blob/master/scripts/crontab.kibini) : le consulter pour connaître les différentes opérations effectuées (et être attentif à bien maintenir les commentaires !).

Pour créer / modifier la crontab, effectuer les modifications nécessaires sur scripts/crontab.kibini, puis, **en tant que user kibini**, lancer la commande :  
```$ crontab crontab.kibini```

De ce fait, **ne pas utiliser** la commande :  
```$ crontab -e```