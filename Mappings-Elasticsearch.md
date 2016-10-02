Pour simplifier la lecture, les mappings sont en YAML. Pour les convertir en JSON pour Elasticsearch, on peut utiliser [Catmandu](http://librecat.org/). Par exemple :  
```$ catmandu convert YAML to JSON < fichier.yaml > fichier.json```

Pour connaître le mapping d'un index tel qu'il est renseigné dans Elasticsearch :  
```$ curl -XGET 'http://localhost:9200/[NOM_INDEX]/_mapping/'```

Voir les mappings : 
* [prets](#prets)
* [reservations](#reservations)
* [rfid](#rfid)
* [entrees](#entrees)
* [webkiosk](#webkiosk)
* [adherents](#adherents)
* [items](#items)

# Prets
```---
mappings:
  issues:
    properties:
      doc_biblionumber:
        type: integer
      doc_collection_ccode:
        index: not_analyzed
        type: string
      doc_collection_lib1:
        index: not_analyzed
        type: string
      doc_collection_lib2:
        index: not_analyzed
        type: string
      doc_collection_lib3:
        index: not_analyzed
        type: string
      doc_collection_lib4:
        index: not_analyzed
        type: string
      doc_cote:
        index: not_analyzed
        type: string
      doc_date_acquisition:
        format: yyyy-MM-dd
        type: date
      doc_date_publication:
        type: integer
      doc_itemnumber:
        type: integer
      doc_localisation:
        index: not_analyzed
        type: string
      doc_site_rattachement:
        index: not_analyzed
        type: string
      doc_support:
        index: not_analyzed
        type: string
      emprunteur_age:
        index: not_analyzed
        type: string
      emprunteur_age_lib1:
        index: not_analyzed
        type: string
      emprunteur_age_lib2:
        index: not_analyzed
        type: string
      emprunteur_age_lib3:
        index: not_analyzed
        type: string
      emprunteur_carte:
        index: not_analyzed
        type: string
      emprunteur_id:
        index: not_analyzed
        type: string
      emprunteur_nb_annee_inscription:
        type: integer
      emprunteur_personnalite:
        index: not_analyzed
        type: string
      emprunteur_rbx_iris:
        index: not_analyzed
        type: string
      emprunteur_rbx_nom_iris:
        index: not_analyzed
        type: string
      emprunteur_rbx_quartier:
        index: not_analyzed
        type: string
      emprunteur_sexe:
        index: not_analyzed
        type: string
      emprunteur_site_inscription:
        index: not_analyzed
        type: string
      emprunteur_type_carte:
        index: not_analyzed
        type: string
      emprunteur_ville:
        index: not_analyzed
        type: string
      pret_arret_bus:
        index: not_analyzed
        type: string
      pret_date_pret:
        format: yyyy-MM-dd HH:mm:ss
        type: date
      pret_date_pret_annee:
        index: not_analyzed
        type: integer
      pret_date_pret_heure:
        index: not_analyzed
        type: integer
      pret_date_pret_jour:
        index: not_analyzed
        type: integer
      pret_date_pret_jour_semaine:
        index: not_analyzed
        type: string
      pret_date_pret_mois:
        index: not_analyzed
        type: integer
      pret_date_pret_semaine:
        index: not_analyzed
        type: integer
      pret_date_retour:
        format: yyyy-MM-dd HH:mm:ss
        type: date
      pret_date_retour_annee:
        index: not_analyzed
        type: integer
      pret_date_retour_heure:
        index: not_analyzed
        type: integer
      pret_date_retour_jour:
        index: not_analyzed
        type: integer
      pret_date_retour_jour_semaine:
        index: not_analyzed
        type: string
      pret_date_retour_mois:
        index: not_analyzed
        type: integer
      pret_date_retour_semaine:
        index: not_analyzed
        type: integer
      pret_duree:
        type: integer
      pret_nb_renouvellements:
        type: integer
      pret_retard:
        type: integer
      pret_site:
        index: not_analyzed
        type: string
      sll_acces:
        index: not_analyzed
        type: string
      sll_collection:
        index: not_analyzed
        type: string
      sll_prets:
        index: not_analyzed
        type: string
      sll_prets_coll:
        index: not_analyzed
        type: string
      sll_public:
        index: not_analyzed
        type: string
... 
```  


# reservations
```---
mappings:
  reserves:
    properties:
      biblionumber:
        type: integer
      collection_ccode:
        index: not_analyzed
        type: string
      collection_lib1:
        index: not_analyzed
        type: string
      collection_lib2:
        index: not_analyzed
        type: string
      collection_lib3:
        index: not_analyzed
        type: string
      collection_lib4:
        index: not_analyzed
        type: string
      date_annulation:
        format: yyyy-MM-dd
        type: date
      date_mise_cote:
        format: yyyy-MM-dd
        type: date
      date_notification:
        format: yyyy-MM-dd
        type: date
      espace:
        index: not_analyzed
        type: string
      etat:
        index: not_analyzed
        type: string
      found:
        index: not_analyzed
        type: string
      localisation:
        index: not_analyzed
        type: string
      motif_annulation:
        index: not_analyzed
        type: string
      reserve_id:
        type: integer
      reservedate:
        format: yyyy-MM-dd
        type: date
      reserveur_age:
        index: not_analyzed
        type: string
      reserveur_age_lib1:
        index: not_analyzed
        type: string
      reserveur_age_lib2:
        index: not_analyzed
        type: string
      reserveur_age_lib3:
        index: not_analyzed
        type: string
      reserveur_carte:
        index: not_analyzed
        type: string
      reserveur_id:
        index: not_analyzed
        type: string
      reserveur_nb_annee_inscription:
        type: integer
      reserveur_personnalite:
        index: not_analyzed
        type: string
      reserveur_rbx_iris:
        index: not_analyzed
        type: string
      reserveur_rbx_nom_iris:
        index: not_analyzed
        type: string
      reserveur_rbx_quartier:
        index: not_analyzed
        type: string
      reserveur_sexe:
        type: string
      reserveur_site_inscription:
        index: not_analyzed
        type: string
      reserveur_type_carte:
        index: not_analyzed
        type: string
      reserveur_ville:
        index: not_analyzed
        type: string
      site_rattach:
        index: not_analyzed
        type: string
      site_retrait:
        index: not_analyzed
        type: string
      support:
        index: not_analyzed
        type: string
...
```  

# rfid
```
---
mappings:
  prets:
    properties:
      borne:
        index: not_analyzed
        type: string
      date:
        properties:
          annee:
            index: not_analyzed
            type: integer
          datetime:
            format: yyyy-MM-dd HH:mm:ss
            type: date
          heure:
            index: not_analyzed
            type: integer
          jour:
            index: not_analyzed
            type: integer
          jour_semaine:
            index: not_analyzed
            type: string
          mois:
            index: not_analyzed
            type: integer
          numero_semaine:
            index: not_analyzed
            type: integer
      etage:
        index: not_analyzed
        type: string
      nb_prets:
        type: integer
  retours:
    properties:
      borne:
        index: not_analyzed
        type: string
      date:
        properties:
          annee:
            index: not_analyzed
            type: integer
          datetime:
            format: yyyy-MM-dd HH:mm:ss
            type: date
          heure:
            index: not_analyzed
            type: integer
          jour:
            index: not_analyzed
            type: integer
          jour_semaine:
            index: not_analyzed
            type: string
          mois:
            index: not_analyzed
            type: integer
          numero_semaine:
            index: not_analyzed
            type: integer
      etage:
        index: not_analyzed
        type: string
      nb_retours:
        type: integer
...

```

# entrees
```
---
mappings:
  camera:
    properties:
      entrees_date:
        format: yyyy-MM-dd HH:mm:ss
        type: date
      entrees_date_annee:
        index: not_analyzed
        type: string
      entrees_date_heure:
        index: not_analyzed
        type: string
      entrees_date_jour:
        index: not_analyzed
        type: string
      entrees_date_jour_semaine:
        index: not_analyzed
        type: string
      entrees_date_mois:
        index: not_analyzed
        type: string
      entrees_date_semaine:
        index: not_analyzed
        type: string
      nb_entrees:
        type: integer
...

```  

# webkiosk
```
---
mappings:
  sessions:
    properties:
      adherent_age:
        index: not_analyzed
        type: string
      adherent_age_lib1:
        index: not_analyzed
        type: string
      adherent_age_lib2:
        index: not_analyzed
        type: string
      adherent_age_lib3:
        index: not_analyzed
        type: string
      adherent_carte:
        index: not_analyzed
        type: string
      adherent_id:
        index: not_analyzed
        type: string
      adherent_nb_annee_inscription:
        type: integer
      adherent_personnalite:
        index: not_analyzed
        type: string
      adherent_rbx_iris:
        index: not_analyzed
        type: string
      adherent_rbx_nom_iris:
        index: not_analyzed
        type: string
      adherent_rbx_quartier:
        index: not_analyzed
        type: string
      adherent_sexe:
        index: not_analyzed
        type: string
      adherent_site_inscription:
        index: not_analyzed
        type: string
      adherent_type_carte:
        index: not_analyzed
        type: string
      adherent_ville:
        index: not_analyzed
        type: string
      session_duree:
        type: integer
      session_espace:
        index: not_analyzed
        type: string
      session_etage:
        index: not_analyzed
        type: string
      session_heure_deb:
        format: yyyy-MM-dd HH:mm:ss
        type: date
      session_heure_deb_annee:
        index: not_analyzed
        type: string
      session_heure_deb_heure:
        index: not_analyzed
        type: string
      session_heure_deb_jour:
        index: not_analyzed
        type: string
      session_heure_deb_jour_semaine:
        index: not_analyzed
        type: string
      session_heure_deb_mois:
        index: not_analyzed
        type: string
      session_heure_deb_semaine:
        index: not_analyzed
        type: string
      session_heure_fin:
        format: yyyy-MM-dd HH:mm:ss
        type: date
      session_heure_fin_annee:
        index: not_analyzed
        type: string
      session_heure_fin_heure:
        index: not_analyzed
        type: string
      session_heure_fin_jour:
        index: not_analyzed
        type: string
      session_heure_fin_mois:
        index: not_analyzed
        type: string
      session_heure_fin_semaine:
        index: not_analyzed
        type: string
      session_poste:
        index: not_analyzed
        type: string
...

```

# Adherents
```
---
mappings:
  inscrits:
    properties:
      action:
        index: not_analyzed
        type: string
      activite_emprunteur:
        index: not_analyzed
        type: string
      activite_emprunteur_bus:
        index: not_analyzed
        type: string
      activite_emprunteur_med:
        index: not_analyzed
        type: string
      activite_utilisateur_webkiosk:
        index: not_analyzed
        type: string
      adherent:
        index: not_analyzed
        type: string
      ages_age:
        type: integer
      ages_lib1:
        index: not_analyzed
        type: string
      ages_lib2:
        index: not_analyzed
        type: string
      ages_lib3:
        index: not_analyzed
        type: string
      borrowernumber:
        index: not_analyzed
        type: string
      communication_courriel:
        index: not_analyzed
        type: string
      communication_telephone_fixe:
        index: not_analyzed
        type: string
      communication_telephone_mobile:
        index: not_analyzed
        type: string
      date:
        format: strict_date_optional_time||epoch_millis
        type: date
      geo_code_postal:
        index: not_analyzed
        type: string
      geo_pays:
        index: not_analyzed
        type: string
      geo_roubaix_iris:
        index: not_analyzed
        type: string
      geo_roubaix_nom_iris:
        index: not_analyzed
        type: string
      geo_roubaix_quartier:
        index: not_analyzed
        type: string
      geo_ville:
        index: not_analyzed
        type: string
      geo_ville15:
        index: not_analyzed
        type: string
      inscription_carte:
        index: not_analyzed
        type: string
      inscription_date_expiration:
        format: yyyy-MM-dd
        type: date
      inscription_date_inscription:
        format: yyyy-MM-dd
        type: date
      inscription_fidelite:
        type: integer
      inscription_personnalite:
        index: not_analyzed
        type: string
      inscription_site_inscription:
        index: not_analyzed
        type: string
      inscription_type_carte:
        index: not_analyzed
        type: string
      sexe:
        index: not_analyzed
        type: string
...

```

# Items
```
---
mappings:
  exemplaires:
    properties:
      abime:
        index: not_analyzed
        type: string
      biblionumber:
        type: integer
      code_barre:
        type: string
      collection_ccode:
        index: not_analyzed
        type: string
      collection_lib1:
        index: not_analyzed
        type: string
      collection_lib2:
        index: not_analyzed
        type: string
      collection_lib3:
        index: not_analyzed
        type: string
      collection_lib4:
        index: not_analyzed
        type: string
      cote:
        index: not_analyzed
        type: string
      date_creation:
        format: yyyy-MM-dd
        type: date
      date_dernier_pret:
        format: yyyy-MM-dd
        type: date
      emprunt:
        index: not_analyzed
        type: string
      localisation:
        index: not_analyzed
        type: string
      perdu:
        index: not_analyzed
        type: string
      prix:
        type: float
      prix_rempla:
        type: float
      retire_collection:
        index: not_analyzed
        type: string
      site_detenteur:
        index: not_analyzed
        type: string
      site_rattach:
        index: not_analyzed
        type: string
      sll_acces:
        index: not_analyzed
        type: string
      sll_collection:
        index: not_analyzed
        type: string
      sll_prets:
        index: not_analyzed
        type: string
      sll_prets_coll:
        index: not_analyzed
        type: string
      sll_public:
        index: not_analyzed
        type: string
      statut:
        index: not_analyzed
        type: string
      support:
        index: not_analyzed
        type: string
      titre:
        type: string
...

```