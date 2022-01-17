**Vous trouverez ici les réponses aux retours qui ont été faits sur le tutoriel par ceux qui l'ont déjà suivi**
(en attendant qu'ils soient intégré au tutoriel)

## Remarques
* si on utilise typescript, on peut  créer le tsconfig.json 
*  "Gestion des évènements"  : les fonctions addItem et setItemValue ne doivent pas prendre un "Event" mais "FormEvent" et "ChangeEvent" respectivement selon TS
* "Gestion des évènements" dans le "b." : à l'explication sur comment rendre le bind implicite, il manque le paramètre à envoyer dans le JSX
	
	onSubmit={() => this.addItem()} devrait être onSubmit={(event) => this.addItem(event)}


## Problèmes Rencontrés
* partie "Créer un composant racine basique", erreurs TS avec React.FC 


## Demandes de précisions
* expliquer ce que sont les presets dans Babel
* expliquer à quoi sert le sourceMapFilename 
* expliquer devtool
* différencier devDependencies et Dependencies


## Questions

* config webpack à quoi sert la ligne à propos des .txt ?

## Suggestions

* expliquer ce qu'est une SPA et comment çà marche ?
* parler du hot-reload
* partie "Créer un composant" :  je ne trouve pas les noms des composants très explicatifs => "ItemCreationComponent" pour moi se rapproche plus d'un "TodoForm" et "ListDisplayComponent" se rapporterait plus à "TodosList" ou bien "Todos" en se servant du pluriel pour donner l'information de "liste". 
* partie "Gestion des évènements" même remarque pour les noms des fonctions d'events => "addItem" est trop générique alors qu'on pourrait avoir un "addTodo"


