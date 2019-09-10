[Accueil de la documentation](https://github.com/remipiquet/todo-list-project/wiki/Documentation-technique)

***

Le fichier store.js gère le stockage au sein du système localStorage du navigateur

Il contient les fonctions suivantes : 

- ## Store
Création d'un nouvel objet s'il n'existe pas dans le localStorage, appel de cet objet le cas échéant
```javascript
function Store(name, callback) {
    callback = callback || function () {};
    this._dbName = name;
    if (!localStorage[name]) {
	var data = {
	    todos: []
	};
        localStorage[name] = JSON.stringify(data);
    }
    callback.call(this, JSON.parse(localStorage[name]));
}
```