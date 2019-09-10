[Accueil de la documentation](https://github.com/remipiquet/todo-list-project/wiki/Documentation-technique)

***

Le fichier app.js correspond au fichier central de l'application.

Ce dernier génère l'application.

Il contient les fonctions suivantes : 

***

- ### Todo
Création d'une nouvelle Todo
```javascript
function Todo(name) {
    this.storage = new app.Store(name);
    this.model = new app.Model(this.storage);
    this.template = new app.Template();
    this.view = new app.View(this.template);
    this.controller = new app.Controller(this.model, this.view);
}
```

***

- ### setView
mise à jour de la vue au chargement de l'application et en fonction du changement d'URL
```javascript
function setView() {
    todo.controller.setView(document.location.hash);
}
```