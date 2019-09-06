# Audit todolistme.net

## Présentation
L’application concurente TODOLISTME propose une gestion des tâches "Todo" similaire à la notre.
L’utilisateur peut entrer ses tâches à effectuer et les classer par groupe de liste et/ou par catégorie.

## Performances
Pour effectuer un test de performance, nous avons utilisé l'outil [PageSpeed Insights](https://developers.google.com/speed/pagespeed/insights/) de Google.

### Résultat mobile
![Chrome Audit todolistme.net](http://remipiquet.org/todolist/img/pageSpeedMobile.png)

### Résultat desktop
![Chrome Audit todolistme.net](http://remipiquet.org/todolist/img/pageSpeedDesktop.png)

### Résultat de l'audit Network (console Google Chrome)
![Chrome Network](http://remipiquet.org/todolist/img/perfChrome.png)

L'application met 25.69s à se charger entièrement en throttling "slow 3G" et 8.40s en "fast 3G".
Nous nous baserons sur ces mesures car 58% du traffic web se fait aujourd'hui sur mobile ([source](https://www.perficientdigital.com/insights/our-research/mobile-vs-desktop-usage-study)).

### Technologies utilisées
![Wappalyzer](http://remipiquet.org/todolist/img/wappalyzer.png)

## Pistes d'amélioration

### Améliorations possibles à court terme : 
- Les images ont une taille imposante et participent à la lenteur de chargement. Ces dernières sont au format PNG. Les formats d'image comme JPEG 2000, JPEG XR et WebP proposent souvent une meilleure compression que les formats PNG ou JPEG. Par conséquent, les téléchargements sont plus rapides et la consommation de données est réduite. Nous préconiserons donc le changement de ces formats.
- Suppression des chargements bloquant (feuilles de style CSS, JS) en différent le chargement des éléments essentiels et non essentiels, ou en utilisant des plugins spécifiques.
- Réduction de l'utilisation de CDN et de bibliothèques : Nous pouvons utiliser par exemple du JavaScript "pur" qui nous permettra grâce au normes ES6+ de se passer de jQuery, et donc de gagner en temps de chargement.
- Refactorisation du code permettant un passage en ES6+, de gagner des lignes de codes et donc du temps de chargement.
- Suppression du widget "Google Plus" (ce réseau social n'existe plus)
- Allongement de la durée de vie du cache et mise en place de cookies permettant une optimisation du chargement lors de visites répétées.
 
### Améliorations possibles à moyen/long terme : 
- Mise en place d'une gestion des accès concurrents (connexion avec un compte).
- Ajout d'une base de données pour gérer les TodoList.

