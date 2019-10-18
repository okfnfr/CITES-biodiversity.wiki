## Bienvenue dans la page de suivi des comptes-rendus des réunions hebdomadaires

Cette page liste le CR de chaque réunion, les décisions prises, les infos partagées, les personnes présentes et les to-do. 
Chaque personne est responsable d'y inscrire son propre compte-rendu du travail réalisé dans la semaine, des to-do en cours. 
Il est possible de s'inspirer des catégories suivantes pour noter ses actions : 

:blue_book: Agenda   
:thumbsup: Decision   
✅ : Done   
:exclamation: Info    
💡 Idea   
:pencil2: To-do

En savoir plus sur :    
* Le [langage Mardown](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet) à utiliser
* La [liste des emojis](https://gist.github.com/rxaviers/7360908)

## CR de la réunion du 2019-10-16
Présents : Ientcho / Marine

#### Révision de l'issue 9 :

La query permettant d'identifier les espèces avec un ID CITES mais dont l'illustration est manquante a été revue.
- 11 858 taxons de type espèce n'ont pas d'illustration.
- le fichier csv contenant la liste de ces 11 858 espèces a été actualisée et déposée sur le GitHub.
Bonus: ajouter, au sein de ce fichier, une variable permettant de savoir si l'espèce est une plante / animal (?)

#### Identification d'une nouvelle issue a créer : 

Créer une liste de tâches non prioritaires identifiées au fur et à mesure de la réalisation des issues.
Par exemple lors de la réalisation de l'issue 9 on constate que:
- 3 fiches Wiki ont un ID CITES mais pas de nom scientifique. Il serait bien d'actualiser ces fiches.
- 42 fiches Wiki ont un ID CITES alors qu'il ne s'agit d'espèces (ex: sous espèce). 







## CR de la réunion du 2019-10-08

#### :pencil2: To-do Daniela   
* Démarrer des tests de rendu de l'API de Wikidata dans une web app Ruby on Rails 
* Faire un compte-rendu lundi avec l'avancement et les difficultés.

J’ai essayé d’utiliser l’api dans une web app rails sans succès pour le moment. Ci-dessous l'erreur que j'ai eu: 
"rails aborted!
OpenURI::HTTPError: 403 Please identify your user agent, see https://meta.wikimedia.org/wiki/User-Agent_policy"
A voir si on croise ce soir un développeur qui pourra nous aider avec ce point: nous avons besoin d'un User-Agent header, mais je ne vois pas comment le faire.  

## CR de la réunion du 2019-10-02
Présentes : Marine / Cécile / Daniela 

Rappel pour la prochaine session du mercredi 9 octobre au LLL :    
➡️ **Chaque équipe doit présenter un point d'étape de 3 minutes**.
* Où on en est
* Les difficultés rencontrées
* De quoi on aurait besoin pour avancer
* La prochaine étape

:dart: Le 17 décembre, chaque équipe présentera sa réalisation   
**Pour nous, cela signifierait idéalement** : 

- Avoir crée le statut CITES dans Wikidata
- Avoir réalisé la correspondance avec la base Species+
- Avoir ajouté dans Wikicommons des photos d'espèces 
- Avoir réalisé un prototype d'interface web avec moteur de recherche textuelle
- Avoir réalisé une fiche taxon améliorée

#### :pencil2: To-do Marine 
* Avancer sur l'issue "Ajout des ID CITES dans Wikidata" : à partir des recherches de IenTcho (query sparql) identifier et déposer sur le Github la liste des espèces qui ont une fiche Wikidata mais dont le statement Id Cites est manquant. 
* Tester Open Refine 

#### :pencil2: To-do Cécile : 
* Faire une proposition d’éléments à présenter lors du point d'étape du mercredi 9

#### :exclamation: Information partagée sur le projet Douanes   
* Slides de mockup d'un projet d'application de reconnaissance d'espèces. ( _voir sur le Drive_ ) 
Ce projet peut nous aider à penser l’organisation / la visualisation des données sur le site CITES. http://cites.okfn.fr/en/home/ 
Pour information, un membre de la communauté Dataforgood ayant des compétences en UX souhaite intégrer le projet courant octobre pour nous aider sur cet aspect expérience utilisateur. 

#### ✅Daniela : Extraction des données à partir de l'API de wikidata     
* Voir l'[issue #7 - Résultat des requêtes](https://github.com/okfnfr/CITES-biodiversity/issues/7#issuecomment-537644835)

#### :pencil2: To-do Daniela   
* Démarrer des tests de rendu de l'API de Wikidata dans une web app Ruby on Rails 
* Faire un compte-rendu lundi avec l'avancement et les difficultés. 

## CR de la réunion du 2019-09-25
Présent.e.s : IenTcho / Marine / Cécile / Daniela 

#### ✅Daniela
* Premier essai d’insertion d'espèces CITES dans Wikidata 
- À partir de l'ID Species+ 
- Conflit entre les espèces synonymes. 

**Exemple sur Species+** : 

https://speciesplus.net/#/taxon_concepts/6046/legal
Species : Phoenicopterus ruber
SYNONYMS : Phoenicopterus roseus Pallas, 1811

**Sur Wikidata** : 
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

#### ✅Daniela : Extraction des données à partir de l'API de wikidata

- Création de [l'issue #7](https://github.com/okfnfr/CITES-biodiversity/issues/7)
- 1er test: espèces et statut juridique CITES Species+ ID
- Tenir Ien Tcho au courant pour aide.
