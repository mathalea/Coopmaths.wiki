====== Git ======
  * Une vidéo tuto --> https://www.youtube.com/watch?v=hPfgekYUKgk
  * La doc Ubuntu --> https://doc.ubuntu-fr.org/git
  * Un tuto --> https://www.hostinger.fr/tutoriels/tuto-git/
  * https://riptutorial.com/fr/git/topic/218/demarrer-avec-git
  * https://git-scm.com/book/fr/v2
  * https://www.pierre-giraud.com/git-github-apprendre-cours/
  * https://www.fxparlant.net/github-ajouter-un-projet-deja-cree/
  * https://help.github.com/en/github/importing-your-projects-to-github/adding-an-existing-project-to-github-using-the-command-line


**Git** est un logiciel de gestion de versions décentralisé. Il est conçu pour être efficace tant avec les petits projets, que les plus importants. 

Git a spécialement été créé pour le développement du noyau linux. 

Ce projet a débuté en 2005, Linus Torvalds voulait créer une alternative au logiciel propriétaire BitKeeper. Depuis, Git a beaucoup évolué et est utilisé par de nombreux projets.

Contrairement à des outils comme SVN ou CVS, Git fonctionne de façon décentralisée, c'est-à-dire que le développement ne se fait pas sur un serveur centralisé, mais chaque personne peut développer sur son propre dépôt. Git facilite ensuite la fusion (//merge//) des différents dépôts.

===== Installation via un terminal =====
<code bash>
sudo apt-get install git
</code>

Verification de la version
<code bash>
git --version
</code>

Définir mon identité
<code bash>
git config --global user.name "Sébastien LOZANO"
git config --global user.email "sebastien.lozano@ac-nancy-metz.fr"
</code>

===== Gérer les dépôts =====

Créer un dépôt dans l'espace privé de mon LAMP
<code bash>
cd /var/www/private
mkdir gitTest
</code>

Initialisation du projet
<code bash>
git init
</code>

Statut global du projet
<code bash>
git status
</code>

Cloner un dépôt distant dans l'espace privé de mon LAMP
où <dépot> est l'url récupérée sur gitHuh
<code bash>
cd /var/www/private
git clone https://<dépot>
</code>

===== Gestion des fichiers =====

<code bash>
  git add <nom_fichier_ou_dossier>
</code>
Cette commande indique à Git que le fichier (ou dossier) nommé "nom_fichier_ou_dossier" devra être versionné.

<code bash>
  git add --all *
</code>  
Permet d'ajouter tout le contenu (fichier et dossier) du dossier.

<code bash>
  git rm <nom_fichier>
</code>  
Supprime le fichier de votre ordinateur, ainsi que du dépôt Git.

<code bash>
  git mv <nom_fichier> <nouvelle_destination>
</code>   
Déplace le fichier.

===== Gestion des commits =====
<code bash>
  git pull
</code>

Met à jour votre dépôt local (à faire avant de commencer à modifier des fichiers pour être sûr de travailler sur leurs dernières versions et avant tout //commit// pour éviter les éventuels conflits avec des modifications effectuées par d'autres utilisateurs entre temps).

<code bash>
  git commit <fichier1> <fichier2>
</code>

Crée un //commit// contenant fichier1 et fichier2. Ces fichiers auront dû être au préalable ajoutés au dépôt avec la commande ''git add''.

> Il s'agit de la validation d'une transaction. Après avoir commis la transaction, les informations traitées par cette transaction seront disponibles pour les autres sessions, c'est-à-dire pour toute autre transaction éventuelle.
> → [[wp>Commit]]

<code bash>
  git commit -a
</code>

Crée un nouveau //commit// contenant tous les changements effectués sur les fichiers (''git add'' n'est donc pas nécessaire avant un ''commit -a'').

<code bash>
  git push origin master
</code>

Envoie le //commit// dans la branche principale "master" du dépôt "origin".

<code bash>
  git add <nom_fichier_ou_dossier>
  git commit -m "commentaire, pourquoi je commit"  
</code>

//commit// pour le //nom_fichier_ou_dossier//

<code bash>
git commit --amend -m "nouveau commentaire pour remplacer celui du dernier commit"
</code>

Modifier le commentaire du dernier //commit//
==== Commandes d'annulation ====

Git dispose de commandes permettant d'annuler des changements effectués. **Attention, ces annulations ne sont pas réversibles** !

^ Commande                                                               ^ Effet       ^                                                                             
| <code bash>git reset --hard HEAD</code>| Annule les changements effectués depuis le dernier //commit//. |
| <code bash>git reset --hard HEAD^</code>| Supprime le dernier //commit//. Cette action peut être répétée autant de fois que vous le désirez. |
| <code bash>git revert commit</code>| Restaure le dépôt tel qu'il l'était lors du //commit// spécifié.|
| | Pour que cette commande fonctionne, il faut que toutes les modifications soient //commitées// (ou annulées avec ''git reset''). |

===== Gestion des branches =====

Git permet une gestion efficace des branches, et des //merges// (fusion de branches). Les branches permettent d'avoir simultanément plusieurs versions de votre programme dans votre dépôt Git. C'est très utile, par exemple pour développer une nouvelle fonctionnalité, tout en gardant la branche principale intacte. Ainsi, vous pouvez toujours faire des changements dans la branche principale (corrections de bugs par exemple), tout en développant en parallèle une nouvelle fonctionnalité.

^ Commandes                                    ^ Effet ^
| <code bash>git branch test</code>            |Crée une nouvelle branche nommée "test".|
| <code bash>git branch</code>                 |Liste les branches présentes dans le dépôt. Le nom de la branche courante est précédé du caractère "*".|
| <code bash>git checkout <nom_branche></code> |Change de branche. Après cette commande, vous aurez alors accès aux fichiers présents\\ dans la branche nommée "nom_branche".|
|Avant de changer de branche, il faut impérativement que tous les changements effectués soient //commités// ou annulés, sinon Git refusera de changer de branche.||
|<code bash>git merge <nom_branche></code>    |Fusionne la branche courante avec la branche nommée "nom_branche". Il se peut qu'il y ait des conflits et que Git\\ ne soit pas capable de les résoudre tout seul. Les conflits apparaissent lors de changements divergents\\ au même endroit dans un fichier. Si il y a des conflits, Git laissera un marquage directement dans le fichier,\\ contenant le code de la branche courante, et celui de la branche que vous voulez fusionner.\\ Vous devrez alors corriger le problème manuellement. Une fois corrigé, vous devez //commiter// les changements pour finaliser le //merge//.|
|<code bash>git reset --hard HEAD</code>|Si jamais vous décidez d'abandonner la fusion, alors exécutez la commande :|
===== Récupération des changements =====

Imaginons que Bob ait implémenté une nouvelle fonctionnalité. Vous voulez naturellement l'intégrer à votre dépôt.
<code bash>
  git remote add bob git://github.com/bob
  git fetch bob
  git merge bob/master
</code>
La première commande crée un alias qui fait pointer bob vers l'adresse du dépôt. Ça permet d'éviter d'avoir à taper l'adresse complète à chaque fois. La deuxième commande récupère les changements que bob a effectués. La troisième commande fusionne les changements de bob avec votre branche courante.
Il existe une commande qui a le même effet que ''git fetch'' suivi de ''git merge'' :
<code bash>
  git pull bob
</code>

===== Mes commandes habituelles =====
^Commandes ^Effet ^
|<code bash>
cd /var/www/private/MathALEA
git pull
</code>|Met à jour votre dépôt local (à faire avant de commencer à modifier des fichiers pour être sûr\\ de travailler sur leurs dernières versions et avant tout commit pour éviter les éventuels conflits avec des modifications\\ effectuées par d'autres utilisateurs entre temps). |
|<code bash>
cd /var/www/private/MathALEA/include
git add mathalea_exercices_4e.js
git commit -m "commentaires perso"
</code>|Commiter mes modifications avant fusion avec le dépôt distant \\ Adapter le chemin au(x) fichier(s) à commiter|
|<code bash>git commit -a -m "commentaires"</code>|si le fichier a déjà été ajouté à l'indes git add et git commit -m en une seule commande|
|<code bash>git log</code>|Pour voir les commit|
|<code bash>git status</code>|Pour voir l'état|
|<code bash></code>||

===== Git - Mes débuts =====

^Commandes ^Effet ^
|<code bash>
cd /var/www/private/
git clone https://github.com/remiangot/MathALEA.git
</code>|Je clone le dépôt distant dans mon répertoire de travail local|
|<code bash> git status </code>| Pour voir dans quelle branche je suis|
|<code bash> git log </code>| Pour voir les derniers commit de la branche|
|<code bash>git checkout Puissances</code>| Je me rends dans la branche puissances|
|Je fais une modif mineure du fichier mathalea_exercices_4e.js \\ Dans la branche Puissances je valide la modif avant push||
|<code bash>
cd include // c\'est le dossier du fichier
git add mathalea_exercices_4e.js
git commit -m "test hello world git" 
</code>|<code bash>git add include/mathalea_exercices_4e.js
git commit -m "test hello world git" </code>|
|<code bash>cd ..</code>| je remonte à la racine|
|<code bash>  git push origin Puissances</code>|je push vers la bonne branche|
|la modif est effective sur gitHub, mes identifiants m'ont été demandés pour le push distant\\
maintenant reste à voir comment merger!\\
Dans ma branche, pour le moment Puissances, je lance la commande||

|<code bash>git merge</code>|Pour mettre à jour ma branche en mergeant les avancées de Master|
|Je sauvegarde le fichier mathalea_exercies_4e.js et je fais une modif majeure pour voir \\ ben c'est tout bon jack! Finalement la commande <code bash>git pull</code> ne me servira plus puisque je bosserai dans ma branche, je teste pour voir --> ça me renvoit déjà à jour!||
|<code bash></code>||

===== Suite au cours sur OPENCLASSROOM =====
https://openclassrooms.com/fr/courses/2342361-gerez-votre-code-avec-git-et-github

^Commandes    ^Effets ^
|<code bash></code>||
|<code bash>git branch nouvelleBranche</code>|Créer une nouvelle branche|
|<code bash>git push origin nouvelleBranche</code>|Pousse la nouvelle branche sur le dépôt distant|
|<code bash>git checkout nouvelleBranche</code>|Se positionner dans nouvelleBranche|
|<code bash>git checkout -b nouvelleBranche</code>|Le deux en même temps|
|<code bash>git checkout brancheA</code>|Se placer dans la brancheA|
|<code bash>git merge brancheB</code>|Une fois dans la branche A! Fusionner les mises à jour de la brancheB avec la brancheA|
|<code bash>git pull origin brancheX</code>|mettre à jour la brancheX locale à partir de la brancheX distante|
|<code bash>git push origin brancheX</code>|mettre à jour la brancheX distante à partir de la brancheX locale |
|<code bash>git branch -d brancheY</code>|supprimer la brancheY locale|
|<code bash>git push origin --delete brancheY</code>|supprimer la brancheY distante|
|<code bash>git branch</code>|Lister les branches locales et connaitre la branche active|
|<code bash>git branch -a</code>|Lister toutes les branches du projet|
|<code bash>git checkout -b brancheX origin/brancheX</code>|Créer une branche locale pour travailler dessus|

|<code bash>git ls-remote</code>|Lister les branches distantes|

===== Bonnes pratiques =====
''CTRL+J'' sous visual studio pour directement lancer un terminal dans le dossier du projet
==== Basiques ====

|<code bash>git branch -a
git checkout brancheX
git pull origin brancheX
</code>|   Après le clonage d'un dépôt, lister toutes les branches et activer une branche en local|
|<code bash>git checkout master
git pull origin master
</code>|    je pull master en local|
|<code bash>git checkout slozano
git merge master
</code>|     je merge master dans slozano en local|
|<code bash>git checkout slozano
git add fichierModifié
git commit -m "commentaires sur la modif ou l'ajout"
git push origin slozano
</code>|      je bosse, je commit, je push sur le dépôt distant|
|<code bash>git push -f origin HEAD^:brancheX</code>|Supprimer le dernier commit distant sur la brancheX| 
|<code bash>git push -f origin HEAD^^:brancheX</code>|Supprimer les deux derniers commits distants sur la brancheX, deux accents circonflexes, etc ...|

Avant de ''merge'' dans une branche j'utilise GitHub avec ce document
{{ :web:gitabletomerge.pdf }}

==== Fusion de plusieurs commits consécutifs sur la même branche ====

|Fusion de plusieurs commits consécutifs sur la même branche.||
|<code bash>git rebase -i 'sha1 du commit précédant'</code>|Avec le sha1 du commit **précédant** celui dans lequel on va squasher|
|On entre alors en mode interactif (on utilise l’éditeur de git). Les commits sont affichés du plus ancien au plus récent.||
|On squash tous les commits que l'on veut concaténer avec le premier, on laisse le premier à pick
<code>
pick fbghnj45 commit à garder
squash jhgfds78 commit1 à fusionner
squash jhgfds78 commit2 à fusionner
squash jhgfds78 commit3 à fusionner
</code>
||
|On valide le squash en quittant (CTRL+X) et on peut indiquer un message pour la fusion des commits||
|<code bash>git push origin slozano</code>|On peut 'push' la fusion de commits|
|Lorsque j'ai un **merge master** intermédiaire dans mes commits||
|<code bash>git merge-base</code>|Dans ma branche pour récupérer le sha1 du commit à la base de notre branche|
|<code bash>git rebase -i 'sha1 du commit à la base de notre branche'</code>|Pour rebaser comme précédemment sans les commits du merge de master|
|<code bash>git push origin slozano</code>|On peut 'push' la fusion de commits|

==== Gestion des conflits ====
Suite à un **git pull origin brancheX**, des conflits apparaissent
|<code bash>git merge --abort</code>|Reporte la gestion des conflits et retourne à l'état antérieur|
|Ou alors Modifier manuellement les fichiers concernés par les conflits, VisualStudion propose des choix au niveau des lignes conflictuelles. Puis ...||
|<code bash>git add les fichiers</code><code bash>git commit -m ""</code><code bash>git push origin branche X</code>|add, commit, push|

==== Ignorer certains fichiers et répertoire du suivi ====
Lorsqu'un fichier ou un répertoire est ignoré, il ne sera pas:
  * suivi par Git
  * signalé par des commandes telles que ''git status'' ou ''git diff''
  * mis en scène avec des commandes telles que ''git add -A''

Pour ignorer les fichiers qui ont déjà été validés dans un référentiel Git
|<code bash>git rm --cached <file></code>| retire le fichier de l'index de suivi|
|<code bash>git rm -r --cached <path></code>| retire le dossier et ses enfants de l'index de suivi|

Reste à commiter et à ajouter les fichiers et dossiers à ignorer dans le fichier ''.gitignore'' en respectant ces quelques règles

<code>
# Lines starting with `#` are comments.

# Ignore files called 'file.ext'
file.ext

# Comments can't be on the same line as rules!
# The following line ignores files called 'file.ext # not a comment'
file.ext # not a comment 

# Ignoring files with full path.
# This matches files in the root directory and subdirectories too.
# i.e. otherfile.ext will be ignored anywhere on the tree.
dir/otherdir/file.ext
otherfile.ext

# Ignoring directories
# Both the directory itself and its contents will be ignored.
bin/
gen/

# Glob pattern can also be used here to ignore paths with certain characters.
# For example, the below rule will match both build/ and Build/
[bB]uild/

# Without the trailing slash, the rule will match a file and/or
# a directory, so the following would ignore both a file named `gen`
# and a directory named `gen`, as well as any contents of that directory
bin
gen

# Ignoring files by extension
# All files with these extensions will be ignored in
# this directory and all its sub-directories.
*.apk
*.class

# It's possible to combine both forms to ignore files with certain
# extensions in certain directories. The following rules would be
# redundant with generic rules defined above.
java/*.apk
gen/*.class

# To ignore files only at the top level directory, but not in its
# subdirectories, prefix the rule with a `/`
/*.apk
/*.class

# To ignore any directories named DirectoryA 
# in any depth use ** before DirectoryA
# Do not forget the last /, 
# Otherwise it will ignore all files named DirectoryA, rather than directories
**/DirectoryA/
# This would ignore 
# DirectoryA/
# DirectoryB/DirectoryA/ 
# DirectoryC/DirectoryB/DirectoryA/
# It would not ignore a file named DirectoryA, at any level

# To ignore any directory named DirectoryB within a 
# directory named DirectoryA with any number of 
# directories in between, use ** between the directories
DirectoryA/**/DirectoryB/
# This would ignore 
# DirectoryA/DirectoryB/ 
# DirectoryA/DirectoryQ/DirectoryB/ 
# DirectoryA/DirectoryQ/DirectoryW/DirectoryB/

# To ignore a set of files, wildcards can be used, as can be seen above.
# A sole '*' will ignore everything in your folder, including your .gitignore file.
# To exclude specific files when using wildcards, negate them.
# So they are excluded from the ignore list:
!.gitignore 

# Use the backslash as escape character to ignore files with a hash (#)
# (supported since 1.6.2.1)
\#*#
</code>

===== GitHub =====
Créer un dépôt sur GitHub et y pousser un dossier local.
  - Créer le nouveau repositorie, cet exemple avec **SauvegardesBash**
  - Dans le repertoire de travail, le suivi git doit être initialisé
  - puis :

^commande^effet^
|<code bash>git remote add origin https://github.com/slozano54/sauvegardesBash.git</code>|Fait le lien avec le dépôt distant|
|<code bash>git push -u origin master</code>|Pousse les fichiers sur le dépôt distant|