[Accueil de la documentation](https://github.com/remipiquet/todo-list-project/wiki/Documentation-technique)

***

Le fichier store.js gère le stockage au sein du système localStorage du navigateur

Il contient les fonctions suivantes : 

- ### Model
Création d'un nouveau modèle de Todo
```javascript
Model.prototype.create = function (title, callback) {
	title = title || '';
	callback = callback || function () {};

	var newItem = {
		title: title.trim(),
		completed: false
	};

	this.storage.save(newItem, callback);
};
```

***

- ### Model.prototype.read
Trouve et retourne un modèle en stockage.
```javascript
Model.prototype.read = function (query, callback) {
	var queryType = typeof query;
	callback = callback || function () {};

	if (queryType === 'function') {
		callback = query;
		return this.storage.findAll(callback);
	} else if (queryType === 'string' || queryType === 'number') {
		query = parseInt(query, 10);
		this.storage.find({ id: query }, callback);
	} else {
		this.storage.find(query, callback);
	}
};
```

***

- ### Model.prototype.update
Mise à jour du modèle
```javascript
Model.prototype.update = function (id, data, callback) {
	this.storage.save(data, callback, id);
};
```

***


- ### Model.prototype.remove
Supprime un modèle du stockage
```javascript
Model.prototype.remove = function (id, callback) {
	this.storage.remove(id, callback);
};
```

***

- ### Model.prototype.removeAll
Supprime toutes les données du stockage
```javascript
Model.prototype.removeAll = function (callback) {
	this.storage.drop(callback);
};
```

***

- ### Model.prototype.getCount
Compte toutes les taches (todos)
```javascript
Model.prototype.getCount = function (callback) {
	var todos = {
		active: 0,
		completed: 0,
		total: 0
	};

	this.storage.findAll(function (data) {
		data.forEach(function (todo) {
			if (todo.completed) {
				todos.completed++;
			} else {
				todos.active++;
			}

			todos.total++;
		});
		callback(todos);
	});
};
};
```