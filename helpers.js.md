[Accueil de la documentation](https://github.com/remipiquet/todo-list-project/wiki/Documentation-technique)

***

Le fichier helpers.js est prévue comme une aide afin de faciliter le travail des développeurs. Il contient les fonctions suivantes : 

***

- ### qs 
Récupère les éléments grâce au sélecteur querySelector.
```javascript
window.qs = function (selector, scope) {
    return (scope || document).querySelector(selector);
};
```

***

- ### qsa 
Récupère les éléments grâce au sélecteur querySelectorAll.
```javascript
window.qsa = function (selector, scope) {
    return (scope || document).querySelectorAll(selector);
};
```

***

- ### $on 
Création d'un gestionnaire d'évènements avec la méthode addEventListener.
```javascript
window.$on = function (target, type, callback, useCapture) {
    target.addEventListener(type, callback, !!useCapture);
};
```

***

- ### $delegate 
Délègue un gestionnaire d'évènements à un parent
```javascript
window.$delegate = function (target, selector, type, handler) {
    function dispatchEvent(event) {
	var targetElement = event.target;
	var potentialElements = window.qsa(selector, target);
	var hasMatch = Array.prototype.indexOf.call(potentialElements, targetElement) >= 0;
	if (hasMatch) {
	    handler.call(targetElement, event);
	}
    }
    var useCapture = type === 'blur' || type === 'focus';
    window.$on(target, type, dispatchEvent, useCapture);
};
```

***

- ### $parent 
Récupère le parent d'un élément HTML
```javascript
window.$parent = function (element, tagName) {
    if (!element.parentNode) {
	return;
    }
    if (element.parentNode.tagName.toLowerCase() === tagName.toLowerCase()) {
	return element.parentNode;
    }
    return window.$parent(element.parentNode, tagName);
};
```
