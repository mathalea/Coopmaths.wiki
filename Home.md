Ce dépôt Github contient toutes les sources pour générer le site Coopmaths.fr.


## Partie statique

La partie statique est générée par HUGO à partir de fichiers écrits en Markdown. Vous retrouverez son explication sur la page [Pages statiques de Coopmaths.fr](Pages-statiques-de-Coopmaths.fr) de ce wiki 


## Exercices à données aléatoires

Dans la rubrique MathALEA du site, il y a plusieurs exercices de mathématiques à **données aléatoires** générés en javascript par les fichiers suivants : 

* `/static/include/mathalea_exercices.js` : pour la création des énoncés

* `/static/include/mathalea.js` : pour la gestion de l'affichage dynamique des exercices et des divers formulaires de paramétrage sur `exercice.html`, `mathalea.html` et `mathalealatex.html`

* `/static/include/mathalea_outils.js` : pour les fonctions utiles à la création des exercices

* `/static/include/mathalea_diaporama.js` pour la gestion de l'affichage des exercices sous la forme d'un diaporama chronométré sur `cm.html`

* `/static/include/alacarte.js` pour la gestion de l'affichage des exercices sur  `alacarte/`

## Documentation

* [Tester les exercices en local](Tester-les-exercices-en-local)

* [Création d'un exercice](Création-d'un-exercice)

* [Fonctions communes](Fonctions) disponibles dans `/static/include/mathalea_outils.js`


