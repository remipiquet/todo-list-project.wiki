[Accueil de la documentation](https://github.com/remipiquet/todo-list-project/wiki/Documentation-technique)

***

Le fichier store.js gère le stockage au sein du système localStorage du navigateur

Il contient les fonctions suivantes : 

- ### Store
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

***

- ### Store.prototype.find
Trouve un élément dans le stockage grâce à une requête
```javascript
Store.prototype.find = function (query, callback) {
	if (!callback) {
		return;
	}

	var todos = JSON.parse(localStorage[this._dbName]).todos;

	callback.call(this, todos.filter(function (todo) {
		for (var q in query) {
			if (query[q] !== todo[q]) {
				return false;
			}
		}
		return true;
	}));
};
```

***

- ### Store.prototype.findAll
Récupère toutes les données présentes dans le stockage
```javascript
Store.prototype.findAll = function (callback) {
	callback = callback || function () {};
	callback.call(this, JSON.parse(localStorage[this._dbName]).todos);
};
```