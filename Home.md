Ce dépôt Github contient toutes les sources pour générer le site Coopmaths.fr avec HUGO.

En plus des ressources statiques pour aider les élèves à travailler les mathématiques, un certain nombre d'exercices sont générés de manière aléatoire.

## Fonctionnement de MathALEA

Les exercices sont définis dans `/static/include/mathalea_exercices.js`.

Ils peuvent ensuite être affichés dans le navigateur (sous forme classique <https://coopmaths.fr/mathalea.html> ou en diaporama chronométré <https://coopmaths.fr/cm.html>) ou on peut récupérer leur code LaTeX (<https://coopmaths.fr/mathalealatex.html>)

Un booléen **sortie_HTML** est défini sur chaque page qui utilise MathALEA car tous les codes LaTeX ne peuvent pas être affichés dans les navigateurs par KaTeX (voir les [limitations](https://katex.org/docs/supported.html)). Suivant la valeur de ce booléen le code LaTeX pourra être différent.

À noter que certains exercices ne sont disponibles que en mode web (ceux qui utilisent de la géométrie dynamique) et d'autres que en mode LaTeX (ceux qui nécessitent des macros comme pour le calcul posé ou les droites graduées).

* [Création d'un exercice](Création-d'un-exercice)
