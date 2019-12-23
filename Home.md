Ce dépôt Github contient toutes les sources pour générer le site Coopmaths.fr avec HUGO.

En plus des ressources statiques pour aider les élèves à travailler les mathématiques, un certain nombre d'exercices sont générés de manière aléatoire.

## Fonctionnement de MathALEA

Les exercices sont définis dans /static/include/mathalea_exercices.js

Un booléen **sortie_HTML** est défini sur chaque page qui utilise MathALEA car tous les codes LaTeX ne peuvent pas être affichés dans les navigateurs par KaTeX (voir les [limitations](https://katex.org/docs/supported.html)).

