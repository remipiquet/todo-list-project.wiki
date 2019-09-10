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

***

- ### Store.prototype.save
Sauvegarde un élément dans la base de données
```javascript
Store.prototype.save = function (updateData, callback, id) {
	var data = JSON.parse(localStorage[this._dbName]);
	var todos = data.todos;
	callback = callback || function () {};
	// Generate an ID
	var newId = ""; 
	var charset = "0123456789";
	for (var i = 0; i < 6; i++) {
		newId += charset.charAt(Math.floor(Math.random() * charset.length));
	}

	// If an ID was actually given, find the item and update each property
	if (id) {
		for (var i = 0; i < todos.length; i++) {
			if (todos[i].id === id) {
				for (var key in updateData) {
					todos[i][key] = updateData[key];
				}
				break;
			}
		}
		localStorage[this._dbName] = JSON.stringify(data);
		callback.call(this, todos);
	} else {
		// Assign an ID 
		updateData.id = Date.now(); // Return the number of milliseconds since 1970/01/01 at 00:00
		todos.push(updateData);
		localStorage[this._dbName] = JSON.stringify(data);
		callback.call(this, [updateData]);
	}
};
```

***

- ### Store.prototype.remove
Supprime un élément de la base de données
```javascript
Store.prototype.remove = function (id, callback) {
	var data = JSON.parse(localStorage[this._dbName]);
	var todos = data.todos;
	var todoId;
	for (var i = 0; i < todos.length; i++) {
		if (todos[i].id == id) {
			todoId = todos[i].id;
		}
	}
	for (var i = 0; i < todos.length; i++) {
		if (todos[i].id == todoId) {
			todos.splice(i, 1);
		}
	}
	localStorage[this._dbName] = JSON.stringify(data);
	callback.call(this, todos);
};
```

***

- ### Store.prototype.drop
Efface et réinitialise la base de données
```javascript
Store.prototype.drop = function (callback) {
	var data = {todos: []};
	localStorage[this._dbName] = JSON.stringify(data);
	callback.call(this, data.todos);
};
```