Les exercices utilisent un appel à différents fichiers javascript. Pour des raisons de sécurité, les navigateurs n'autorisent pas ces appels en local, il faut donc déposer les fichiers sur internet ou lancer un serveur web.

## Serveur HTTP local simple

* Il faut tout d'abord installer Python 3.xx sur son ordinateur (<https://www.python.org/downloads/>).
* On peut vérifier la version installée en tapant `python -V` dans un terminal ou l'invite de commande de windows.
* On télécharge la dernière version de [Coopmaths](https://github.com/remiangot/Coopmaths/archive/master.zip).
* Avec le terminal ou l'invite de commande, on se rend dans le répertoire static de Coopmaths `cd Bureau`, `cd Coopmaths`...
* On lance le serveur `python3 -m http.server`.
* On ouvre son navigateur à la page `localhost:8000`.
* On peut lancer la page exercice.html pour tester un exercice.

Source : <https://developer.mozilla.org/fr/docs/Apprendre/Common_questions/configurer_un_serveur_de_test_local>