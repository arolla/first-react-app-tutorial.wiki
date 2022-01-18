**Vous trouverez ici les réponses aux retours qui ont été faits sur le tutoriel par ceux qui l'ont déjà suivi**
(en attendant qu'ils soient intégré au tutoriel)

## Remarques
* si on utilise typescript, on peut  créer le tsconfig.json 
*  "Gestion des évènements"  : les fonctions addItem et setItemValue ne doivent pas prendre un "Event" mais "React.FormEvent" et "React.ChangeEvent"



## Problèmes Rencontrés

* la version 5 de webpack ne marche pas avec la version 4 de webpack-server car il y a un bug 

* partie "Créer un composant racine basique", erreurs TS avec React.FC 
* " Informer le composant d'affichage", au "7." en tant que classe : la fonction "onAddItem" est appelée avec un objet alors qu'elle devrait juste prendre une string

`this.props.onAddItem({item: this.state.item}); `  devrait être `this.props.onAddItem(this.state.item);`

* "Gestion des évènements" dans le "b." : à l'explication sur comment rendre le bind implicite, il manque le paramètre à envoyer dans le JSX
	
	`onSubmit={() => this.addItem()}` devrait être `onSubmit={(event) => this.addItem(event)}`
## Demandes de précisions
* **expliquer ce que sont les presets dans Babel**

Ce sont des réglages d'environnement pour bénéficier des dernières nouveautés de javascript (voir le preset [@babel/preset-env](https://babeljs.io/docs/en/babel-preset-env#:~:text=%40babel%2Fpreset%2Denv%20is,your%20target%20environment(s)))
Il y a aussi un preset pour react[@babel/preset-react](https://babeljs.io/docs/en/babel-preset-react) et typescript [@babel/preset-typescript](https://babeljs.io/docs/en/babel-preset-typescript)

* **expliquer à quoi sert le sourceMapFilename**

un [source map](https://developer.mozilla.org/fr/docs/Tools/Debugger/How_to/Use_a_source_map) est un mapping entre le code source et le code généré. Il va servir au débogage du code dans le navigateur lors de la phase de développement.

* **expliquer devtool**

c'est un plugin chrome pour aider au deboggage notamment pour suivre l'état de ce qui est stocké dans le store redux.

* **différencier devDependencies et Dependencies**

Dans le package.json, les dependencies contiennent les packages de production et les devDependencies les packages pour la phase de développement.

Pour installer un package pour la prod : `npm install <package-name> --save-prod` ou  `npm install <package-name>` (par défaut prod)

Pour installer un package pour dev/test : `npm install <package-name> --save-dev` 

* **expliquer les props**

C'est le nom donné aux paramètres d'entrée d'un composant (qu'il reçoit de l'extérieur comme par exemple de son parent).


## Questions

* config webpack à quoi sert la ligne à propos des .txt ?
*  "Gestion de l'état du composant" : dans l'implémentation de "setItemValue", le if sur l'event est-il nécessaire ? Dans quel cas cette fonction peut-elle être appelée avec un event null ?
* "Informer le composant d'affichage": comme la props "items" n'est pas optionnelle, je ne comprends pas pourquoi on doit faire `props = { items: [] }` dans le constructor car de toute façon, App.tsx me demande de donner une valeur à passer à "ListDisplayComponent". De plus, cela ré-écrit les props envoyés, c'est comme re-définir un paramètre dans une fonction  dès le début, cela n'a pas de sens, ou alors je comprends mal ?



## Suggestions

* expliquer ce qu'est une SPA et comment çà marche ?
* parler du hot-reload
* partie "Créer un composant" :  je ne trouve pas les noms des composants très explicatifs => "ItemCreationComponent" pour moi se rapproche plus d'un "TodoForm" et "ListDisplayComponent" se rapporterait plus à "TodosList" ou bien "Todos" en se servant du pluriel pour donner l'information de "liste". 
* partie "Gestion des évènements" même remarque pour les noms des fonctions d'events => "addItem" est trop générique alors qu'on pourrait avoir un "addTodo"


