## CR du 2019-10-02

_Daniela_

### 1. 1er test Extraction des données à partir de l'API de wikidata: 
https://github.com/okfnfr/CITES-biodiversity/issues/7#issuecomment-537644835

### 2. Démarrer tests API dans Ruby on Rails web app. 
Faire un compte-rendu lundi avec l'avancement et les difficultés. 

## CR du 2019-09-25

_Daniela_

### 1. Premier essai d’insertion d'espèces CITES dans Wikidata 

- À partir de l'ID Species+ 
- Conflit entre les espèces synonymes. 

#### Exemple, sur Species+: 

https://speciesplus.net/#/taxon_concepts/6046/legal
Species : Phoenicopterus ruber
SYNONYMS : Phoenicopterus roseus Pallas, 1811

#### Sur Wikidata: 
**Greater Flamingo (Q179863)**
https://www.wikidata.org/wiki/Q179863
Species : Phoenicopterus roseus
Ajouté: 
CITES Species+ ID : 6046

Suivi de conflit avec:
**Flamant des Caraïbes(Q208004)**
https://www.wikidata.org/wiki/Q208004
Species : Phoenicopterus ruber

--> CITES Species+ ID : 6046 supprimé de Phoenicopterus roseus, Greater Flamingo (Q179863). 

### 2. Extraction des données à partir de l'API de wikidata

- Création de [l'issue #7](https://github.com/okfnfr/CITES-biodiversity/issues/7)
- 1er test: espèces et statut juridique CITES Species+ ID
- Tenir Ien Tcho au courant pour aide.
