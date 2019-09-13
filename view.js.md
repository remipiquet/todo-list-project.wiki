[Accueil de la documentation](https://github.com/remipiquet/todo-list-project/wiki/Documentation-technique)

***

Ce fichier va gérer la vue, donc l’affichage du template.

Il contient les fonctions suivantes : 

- ### -	View 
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

- ### -	View.prototype._removeItem 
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

- ### -	View.prototype._clearCompletedButton  
Affiche ou cache le bouton « Clear completed »
```javascript
View.prototype._clearCompletedButton = function (completedCount, visible) {
	this.$clearCompleted.innerHTML = this.template.clearCompletedButton(completedCount);
	this.$clearCompleted.style.display = visible ? 'block' : 'none';
};
```

***

- ### -	View.prototype._setFilter  
Sélectionne le bouton de filtre activé.
```javascript
View.prototype._setFilter = function (currentPage) {
	qs('.filters .selected').className = '';
	qs('.filters [href="#/' + currentPage + '"]').className = 'selected';
};
```

***

- ### -	View.prototype._elementComplete  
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

- ### -	View.prototype._editItem 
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

- ### -	View.prototype._editItemDone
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

- ### -	View.prototype.render
```javascript
View.prototype.render = function (viewCmd, parameter) {
	var self = this;
	var viewCommands = {
                // Type command here
	};
	viewCommands[viewCmd]();
};
```
Lance une des fonctions suivantes :
    * showEntries
    Lance une des fonctions suivantes :
```javascript
showEntries: function () {
	self.$todoList.innerHTML = self.template.show(parameter);
},
```

***