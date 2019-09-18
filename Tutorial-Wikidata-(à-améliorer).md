## Introduction

Dans Wikidata, chaque entrée, qu’il s’agisse d’un concept, sujet ou objet, a sa propre page est représenté par plusieurs caractéristiques. 

* Le constat du projet CITES : certaines espèces qui sont dans Wikidata ont déjà un identifiant CITES attribué. 

## Les statements

**Chaque élément de WikiData est constitué d’un ensemble de “Statements”, soit, des catégories de données qui caractérisent l’élément.** 

* Exemple : Marie Curie 
L’item “Marie Curie” sera représentée par plusieurs “statements” comme sa profession, sa photo, son lieu de naissance, ses prix et récompenses reçues, pays de nationalité etc. 

* Exemple : Paris
Statements : Continent, Pays, Capitale de, Population, Maire, Saint Patron, Devise etc.. 

* Exemple pour les espèces : Chouette des pagodes
Statements :  taxon name (nom de l’espèce en latin, référence scientifique), statut de conservation IUCN, taxon common name (nom commun de l’espèce), IUCN-ID

**Il faut maintenant créer le statement CITES-ID**

→ Les utilisateurs de Wikidata ont la possibilité de créer de nouvelles propriétés mais leur validation doit être validée par la communauté WikiData. Cela n’est pas immédiat et peut prendre quelques jours.

Dans la partie “Identifiers”, la propriété “CITES Species+ ID” avait déjà été crée. 
![ID Cites](https://github.com/okfnfr/CITES-biodiversity/blob/master/img/ID_CITES_documentation.png)

## Rajouter de nouveaux statements et faire correspondre les données

Afin de savoir dans quel pays proviennent les espèces et quel est leur statut juridique de protection, et d'autres informations utiles, on pourrait ajouter d’autres propriétés comme : le statut juridique CITES (les annexes), la couverture Pays, une photo s'il n'y en n'a pas déjà. (Pour cela il faut que ces données - par exemple, les photos - aient une licence ouverte domaine public.) 

> Dans notre cas, nous disposons de plusieurs fichiers contenant des information sur les espèces CITES, mais ils ne sont pas en usage libre. (la base Species+) 

L’objectif est maintenant de rajouter en bulk dans Wikidata les espèces manquantes de la base CITES. (on a remarqué que seules certaines espèces y étaient..) 

Dans les données dont nous disposons, nous isolons : le nom scientifique de l’espèce (appelé taxon) qui est le nom utilisé en règle générale pour identifier les espèces + l’ID Cites qui est déjà crée.  
Puis nous créons un tableau de correspondance entre : 
L’ID WikiData  ←→ l’ID Cites

Cette correspondance est réalisée grâce à un outil appelé “Mix & Match” 
→ import dans Mix'n'Match https://tools.wmflabs.org/mix-n-match/import.php

### Mix'n'match catalogue ID : 364
[identifiers for taxons in the CITES Species+ database](https://tools.wmflabs.org/mix-n-match/#/catalog/364) 

![mix and match cites ID](https://github.com/okfnfr/CITES-biodiversity/blob/master/img/Mix_and_match_identifier.png)

### Sparql 
http://tinyurl.com/h589574

![Wikidata Sparql query](https://github.com/okfnfr/CITES-biodiversity/blob/master/img/Wikidata_Query.png)

`SELECT ?item ?itemLabel ?nomSc ?image ?idCITES
WHERE {
  ?item wdt:P2040 ?idCITES .
  ?item wdt:P225 ?nomSc .
  OPTIONAL { ?item wdt:P18 ?image . }`
  
`SERVICE wikibase:label { bd:serviceParam wikibase:language "fr" }
} LIMIT 200`