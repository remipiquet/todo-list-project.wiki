## 1- helpers.js

Le fichier helpers.js est prévue comme une aide afin de faciliter le travail des développeurs. Il contient les fonctions suivantes : 

- qs : Récupère les éléments grâce au sélecteur querySelector.
```javascript
window.qs = function (selector, scope) {
    return (scope || document).querySelector(selector);
};
```

- qsa : Récupère les éléments grâce au sélecteur querySelectorAll.
```javascript
window.qsa = function (selector, scope) {
    return (scope || document).querySelectorAll(selector);
};
```

- $on : Création d'un gestionnaire d'évènements avec la méthode addEventListener.
```javascript
window.$on = function (target, type, callback, useCapture) {
    target.addEventListener(type, callback, !!useCapture);
};
```
