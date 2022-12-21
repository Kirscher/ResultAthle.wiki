# Objectifs

Créer un pipeline pour récupérer les données d'une compétition d'athlétisme (course sur route, trail, cross, ...)
retourner ces données sous la forme d'une table. Par la suite, exploiter cette table pour créer des statistiques et visualisations sur les compétitions

# Format d'une URL de bases.athle

+ ? avant la requête
+ & pour ajouter des paramètres à la recherche
+ bases.athle.fr/asp.net/liste.aspx?frmbase=resultats&frmmode=1&frmespace=0&frmcompetition=274211

## Liste des paramètres pour une recherche par athlète

- frmsaison
- frmclub
- frmnom
- frmprenom
- frmsexe
- frmlicence
- frmdepartement
- frmligue
- frmcomprch

# Utilisation de la fonction de scraping


Pour récupérer le fichier `.csv` contenant la liste des résultats d'une compétition running du site de résultats bases.athle, on peut utiliser le notebook __scraping.ipynb__ ou simplement la commande suivante :

```sh
$ python scraping.py "url" nb_pages
```

avec `url` l'url de bases.athle de la compétition à scraper et `nb_pages` le nombre de pages de résultats que l'on souhaite scrapper.

Exemple : 
![image](https://user-images.githubusercontent.com/85068746/208872719-895ea70c-ce86-4590-becc-1573a03d0eff.png)

La sortie de la ligne de commande affiche : 
+ le __dictionnaire__ contenant les informations sur la compétition (*nom*, *lieu*, *date*, *département*, *label*)
+ les __10 premières lignes__ de résultats

Le fichier `.csv` correspondant est ensuite enregistré dans le dossier courant sous le nom `output.csv`

## Informations sur le dataframe
![image](https://user-images.githubusercontent.com/85068746/208876404-7cc11a8a-b67f-4556-9390-15433d62633f.png)

