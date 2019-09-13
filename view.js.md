[Accueil de la documentation](https://github.com/remipiquet/todo-list-project/wiki/Documentation-technique)

***

Ce fichier va gérer la vue, donc l’affichage du template.

Il contient les fonctions suivantes : 

- ### View 
Définit le template à utiliser et prépare les éléments du DOM à cibler.
```javascript
function View(template) {
	this.template = template;

	this.ENTER_KEY = 13;
	this.ESCAPE_KEY = 27;

	this.$todoList = qs('.todo-list');
	this.$todoItemCounter = qs('.todo-count');
	this.$clearCompleted = qs('.clear-completed');
	this.$main = qs('.main');
	this.$footer = qs('.footer');
	this.$toggleAll = qs('.toggle-all');
	this.$newTodo = qs('.new-todo');
}
```

***

- ### View.prototype._removeItem 
Suppression d’un item.
```javascript
View.prototype._removeItem = function (id) {
	var elem = qs('[data-id="' + id + '"]');

	if (elem) {
		this.$todoList.removeChild(elem);
	}
};
```

***

- ### View.prototype._clearCompletedButton  
Affiche ou cache le bouton « Clear completed »
```javascript
View.prototype._clearCompletedButton = function (completedCount, visible) {
	this.$clearCompleted.innerHTML = this.template.clearCompletedButton(completedCount);
	this.$clearCompleted.style.display = visible ? 'block' : 'none';
};
```

***

- ### View.prototype._setFilter  
Sélectionne le bouton de filtre activé.
```javascript
View.prototype._setFilter = function (currentPage) {
	qs('.filters .selected').className = '';
	qs('.filters [href="#/' + currentPage + '"]').className = 'selected';
};
```

***

- ### View.prototype._elementComplete  
Gère si une tache est terminée ou non.
```javascript
View.prototype._elementComplete = function (id, completed) {
	var listItem = qs('[data-id="' + id + '"]');

	if (!listItem) {
		return;
	}

	listItem.className = completed ? 'completed' : '';

	// In case it was toggled from an event and not by clicking the checkbox
	qs('input', listItem).checked = completed;
};
```

***

- ### View.prototype._editItem 
Gère l’édition d’une tache.
```javascript
View.prototype._editItem = function (id, title) {
	var listItem = qs('[data-id="' + id + '"]');

	if (!listItem) {
		return;
	}

	listItem.className = listItem.className + ' editing';

	var input = document.createElement('input');
	input.className = 'edit';

	listItem.appendChild(input);
	input.focus();
	input.value = title;
};
```

***

- ### View.prototype._editItemDone
Remet en place la vue d'une tâche lorsqu'elle est terminée.
```javascript
View.prototype._editItemDone = function (id, title) {
	var listItem = qs('[data-id="' + id + '"]');

	if (!listItem) {
		return;
	}

	var input = qs('input.edit', listItem);
	listItem.removeChild(input);

	listItem.className = listItem.className.replace('editing', '');

	qsa('label', listItem).forEach(function (label) {
		label.textContent = title;
	});
};
```

***

- ### View.prototype.render
```javascript
View.prototype.render = function (viewCmd, parameter) {
	var self = this;
	var viewCommands = {
                // Type function here
	};
	viewCommands[viewCmd]();
};
```
Lance une des fonctions suivantes : 

#### -> showEntries
Affiche les taches
```javascript
showEntries: function () {
	self.$todoList.innerHTML = self.template.show(parameter);
},
```
#### -> removeItem 
Supprime une tache
```javascript
removeItem: function () {
	self._removeItem(parameter);
},
```
#### -> updateElementCount 
Met à jour le nombre de taches
```javascript
updateElementCount: function () {
	self.$todoItemCounter.innerHTML = self.template.itemCounter(parameter);
},
```
#### -> clearCompletedButton
Gère le bouton Clear completed
```javascript
clearCompletedButton: function () {
	self._clearCompletedButton(parameter.completed, parameter.visible);
},
```
#### -> contentBlockVisibility
Affiche ou non le footer de l’application.
```javascript
contentBlockVisibility: function () {
	self.$main.style.display = self.$footer.style.display = parameter.visible ? 'block' : 'none';
},
```
#### -> toggleAll   
Vérification des éléments.
```javascript
toggleAll: function () {
	self.$toggleAll.checked = parameter.checked;
},
```
#### -> setFilter
Gère l’affichage des filtres.
```javascript
setFilter: function () {
	self._setFilter(parameter);
},
```
#### -> clearNewTodo
Vide la valeur de l’input qui gère la valeur de la tache.
```javascript
clearNewTodo: function () {
	self.$newTodo.value = '';
},
```
#### -> elementComplete
Gère une tache terminée.
```javascript
elementComplete: function () {
	self._elementComplete(parameter.id, parameter.completed);
},
```
#### -> editItem
Gère l’affichage d’une tache en cours de modification.
```javascript
editItem: function () {
	self._editItem(parameter.id, parameter.title);
},
```
#### -> editItemDone
Gère l’affichage d’une tache dont la modification est terminée.
```javascript
editItemDone: function () {
	self._editItemDone(parameter.id, parameter.title);
}
```

***

- ### View.prototype._itemId
Récupère l’id d’une tache.
```javascript
View.prototype._itemId = function (element) {
	var li = $parent(element, 'li');
	return parseInt(li.dataset.id, 10);
};
```

***

- ### View.prototype._bindItemEditDone
EventListener sur la validation d’une tache.
```javascript
View.prototype._bindItemEditDone = function (handler) {
	var self = this;
	$delegate(self.$todoList, 'li .edit', 'blur', function () {
		if (!this.dataset.iscanceled) {
			handler({
				id: self._itemId(this),
				title: this.value
			});
		}
	});

	$delegate(self.$todoList, 'li .edit', 'keypress', function (event) {
		if (event.keyCode === self.ENTER_KEY) {
			// Remove the cursor from the input when you hit enter just like if it
			// were a real form
			this.blur();
		}
	});
};
```

***


- ### View.prototype._bindItemEditCancel
EventListener sur l’annulation de la modification d’une tache.
```javascript
View.prototype._bindItemEditCancel = function (handler) {
	var self = this;
	$delegate(self.$todoList, 'li .edit', 'keyup', function (event) {
		if (event.keyCode === self.ESCAPE_KEY) {
			this.dataset.iscanceled = true;
			this.blur();

			handler({id: self._itemId(this)});
		}
	});
};
```

***

- ### View.prototype.bind
Lien entre les éléments du controller et de la vue.
```javascript
View.prototype.bind = function (event, handler) {
	var self = this;
	if (event === 'newTodo') {
		$on(self.$newTodo, 'change', function () {
			handler(self.$newTodo.value);
		});

	} else if (event === 'removeCompleted') {
		$on(self.$clearCompleted, 'click', function () {
			handler();
		});

	} else if (event === 'toggleAll') {
		$on(self.$toggleAll, 'click', function () {
			handler({completed: this.checked});
		});

	} else if (event === 'itemEdit') {
		$delegate(self.$todoList, 'li label', 'dblclick', function () {
			handler({id: self._itemId(this)});
		});

	} else if (event === 'itemRemove') {
		$delegate(self.$todoList, '.destroy', 'click', function () {
			handler({id: self._itemId(this)});
		});

	} else if (event === 'itemToggle') {
		$delegate(self.$todoList, '.toggle', 'click', function () {
			handler({
				id: self._itemId(this),
				completed: this.checked
			});
		});

	} else if (event === 'itemEditDone') {
		self._bindItemEditDone(handler);

	} else if (event === 'itemEditCancel') {
		self._bindItemEditCancel(handler);
	}
};
```