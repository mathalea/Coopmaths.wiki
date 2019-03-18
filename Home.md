# Documentation de Math.ALEA

## Liste des fonctions disponibles pour la création d'exercices

* randint(min,max)

Un entier aléatoire compris entre min et max.

* creer_couples(E1, E2, nombre_de_couples_min = 10)

Créer tous les couples possibles avec un élément de E1 et un élément de E2

L'ordre est pris en compte, donc on pourra avoir (3,4) et (4,3). Si le nombre de couples possibles est inférieur à nombre_de_couples_min alors on concatène 2 fois la même liste mais avec des ordres différents.

