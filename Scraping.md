## Scraping des résultats depuis bases.athle

Objectifs :

créer un pipeline pour récupérer les données d'une compétition d'athlétisme (course sur route, trail, cross, ...)
retourner ces données sous la forme d'une table relationnelle
par la suite, exploiter cette table pour créer des statistiques et visualisations sur les compétitions
Format d'une URL de bases.athle :

+ ? avant la requête
+ & pour ajouter des paramètres à la recherche
+ bases.athle.fr/asp.net/liste.aspx?frmbase=resultats&frmmode=1&frmespace=0&frmcompetition=274211

Liste des paramètres pour une recherche par athlète :

- frmsaison
- frmclub
- frmnom
- frmprenom
- frmsexe
- frmlicence
- frmdepartement
- frmligue
- frmcomprch