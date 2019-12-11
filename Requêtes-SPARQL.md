# Développement des requêtes SPARQL

Voici les résultats d'une éxploration des données sur Wikidata pour le projet CITES.  
On utilise le language SPARQL pour faire des requêtes sur cette base.

## Ressources

**Wikidata Query Service**  
(Interface interactive de requêtage sur Wikidata)    
https://query.wikidata.org/
* la requête saisie dans la fenêtre interactive est ensuite encodé dans l'url qui peut être ensuite sauvegardé, ou bien transformé pour renvoyer les résultats en format JSON.

**SPARQL in 11 minutes**  
Très bonne intro ; à voir pour comprendre la suite    
https://www.youtube.com/watch?v=FvGndkpa4K0

**SPARQL Cheat Sheet**  
http://www.iro.umontreal.ca/~lapalme/ift6281/sparql-1_1-cheat-sheet.pdf

**Wikidata:SPARQL tutorial**  
https://www.wikidata.org/wiki/Wikidata:SPARQL_tutorial

**Exemple d'un `item` Wikidata ayant un ID CITES**  
Giant Panda : https://www.wikidata.org/wiki/Q33602

## Requêtes Utiles

Dans les exemples dessous, retirer la ligne `LIMIT 200` pour afficher les résultats complets.  

### Trouver tous les taxons ayant un ID CITES en Wikidata
Cliquer [**ici**](https://tinyurl.com/y3yqkm2r) pour exécuter
```
SELECT ?idCITES ?item ?itemLabel ?nomSc ?taxonRank 
WHERE {
  ?item wdt:P2040 ?idCITES .
  ?item wdt:P225 ?nomSc .
  ?item wdt:P105 ?taxonRank  # trouver le taxon rank

  SERVICE wikibase:label { bd:serviceParam wikibase:language "en" }  # extraire les ?itemLabel en anglais
} 
LIMIT 200
```

### Trouver les taxons ayant un ID CITES en affichant les URLs des images 
Cliquer [**ici**](https://tinyurl.com/yxfsxny2) pour exécuter  
```
SELECT ?idCITES ?item ?itemLabel ?nomSc ?taxonRank (GROUP_CONCAT(?image) AS ?images)
WHERE {
  ?item wdt:P2040 ?idCITES .
  ?item wdt:P225 ?nomSc .
  ?item wdt:P105 ?taxonRank  # trouver le taxon rank
  OPTIONAL { ?item wdt:P18 ?image . }
  
  SERVICE wikibase:label { bd:serviceParam wikibase:language "fr" }
}
GROUP BY ?idCITES ?item ?itemLabel ?nomSc ?taxonRank
LIMIT 200
```
Notes :
* Sans le GROUP_CONCAT() le même ID CITES peut apparaître sur plusieurs lignes, dont une pour chaque image associée.
* Les urls sont donc concaténer dans la même cellule pour éviter ce phénomène.

### Afficher les espèces ayant un ID CITES mais sans aucune image associée
Cliquer [**ici**](https://tinyurl.com/y2tr4lxz) pour exécuter    
```
SELECT ?idCITES ?item ?itemLabel ?taxonRank ?nomScientific ?taxonCommonName ?taxonCommonName_lang ?image
WHERE {
 ?item wdt:P2040 ?idCITES .
 ?item wdt:P225 ?nomScientific .
  
 OPTIONAL { ?item wdt:P105 ?taxonRank . }
 OPTIONAL { 
   ?item wdt:P1843 ?taxonCommonName . 
   FILTER (lang(?taxonCommonName) = "en" || lang(?taxonCommonName) = "fr") .  # restreindre par langue
   BIND(lang(?taxonCommonName) AS ?taxonCommonName_lang)  # extraire le code langue 
          }
 OPTIONAL { ?item wdt:P18 ?image . }
 
 FILTER ( ! BOUND(?image) || isBlank(?image))  # retirer cette ligne pour inclure les items avec images
 
 SERVICE wikibase:label { bd:serviceParam wikibase:language "en" }
} 
ORDER BY ASC (?idCITES)
LIMIT 200
```
Notes :
* la requête affiche aussi les noms communs, s'ils existent (mais il faut vérifier pour chaque cas si le nom commun précise uniquement une espèce ou plusieurs ..)
* la variable, `itemLabel`, représente l'intitulé d'une fiche espèce dans Wikidata (l'étiquette de l'item).  À mon avis, il ne faut pas utiliser `itemLabel` pour faire des recherches car éventuellement moins exacte
* un ID CITES peut apparaître plusieurs fois dans les résultats s'il possède plusieurs noms communs (`taxonCommonName`).
* "taxon rank = Q7432" corréspond à une espèce  
* la requête extrait les noms communs uniquement en anglais ou en français s'ils existent 
* en générale, il faut préférer le nom scientifique pour faire des recherches sur internet

### Combien d'items ayant un ID CITES manquent des photos ?  
Cliquer [**ici**](https://tinyurl.com/y2qp77ao) pour exécuter  
```
SELECT (COUNT( DISTINCT ?item) as ?count) 
WHERE {
 ?item wdt:P2040 ?idCITES .
 ?item wdt:P225 ?nomScientific .
  
 OPTIONAL { ?item wdt:P18 ?image . }
 
 FILTER ( ! BOUND(?image) || isBlank(?image)) 
} 
```
  
Réponse : **11 901** au 1 octobre 2019 (pour les ~19000 espèces qui ont déjà un ID CITES)  

### Entrée Wikidata possédant un identifiant SPECIES+ sans image déclarée

> **11890 entrées Wikidata sur 19993** (presque 60%)

```
https://query.wikidata.org/#SELECT%20%3Fitem%20%3FitemLabel%20%3Fvalue%0AWHERE%0A%7B%0A%20%20%20%20%3Fitem%20wdt%3AP2040%20%3Fvalue%20.%0A%20%20%20%20MINUS%20%7B%20%3Fitem%20wdt%3AP18%20%5B%5D%20%7D%20.%0A%09SERVICE%20wikibase%3Alabel%20%7B%20bd%3AserviceParam%20wikibase%3Alanguage%20%22fr%22%20%7D%0A%7D%0AORDER%20BY%20%3FstreetLabel
```

* [Lien de la requête](https://query.wikidata.org/#SELECT%20%3Fitem%20%3FitemLabel%20%3Fvalue%0AWHERE%0A%7B%0A%20%20%20%20%3Fitem%20wdt%3AP2040%20%3Fvalue%20.%0A%20%20%20%20MINUS%20%7B%20%3Fitem%20wdt%3AP18%20%5B%5D%20%7D%20.%0A%09SERVICE%20wikibase%3Alabel%20%7B%20bd%3AserviceParam%20wikibase%3Alanguage%20%22fr%22%20%7D%0A%7D%0AORDER%20BY%20%3FstreetLabel) 
    
### Requêter selon la présence d'une chaîne de caractères dans le nom scientific ainsi que de la présence d'un ID CITES (P2040)
  
```
# Ex: trouver toutes les espèces CITES dont le nom scientific contient la chaîne "panther"
SELECT ?idCITES ?item ?itemLabel ?nomScientific ?taxonRank
WHERE {
  ?item wdt:P2040 ?idCITES .
  ?item wdt:P225 ?nomScientific .
  ?item wdt:P105 ?taxonRank  # retourner le taxon rank

  FILTER(CONTAINS(LCASE(?nomScientific), "panther")) # critère de recherche: "panther" (en miniscule)
        
  SERVICE wikibase:label { bd:serviceParam wikibase:language "en" }  # extraire les ?itemLabel en anglais
}
```
  
Notes:
* La recherche s'effectue sur des chaînes de caractères en miniscule (LCASE)  
  
### Entrées Wikidata sans carte de répartition

> **18682 résultats**   
En gros 1 000 entrées sur 20 000 ont une carte de répartition. 

```
https://query.wikidata.org/#SELECT%20%3Fitem%20%3FitemLabel%20%3Fvalue%0AWHERE%0A%7B%0A%20%20%20%20%3Fitem%20wdt%3AP2040%20%3Fvalue%20.%0A%20%20%20%20MINUS%20%7B%20%3Fitem%20wdt%3AP181%20%5B%5D%20%7D%20.%0A%09SERVICE%20wikibase%3Alabel%20%7B%20bd%3AserviceParam%20wikibase%3Alanguage%20%22fr%22%20%7D%0A%7D%0AORDER%20BY%20%3FstreetLabel
```

