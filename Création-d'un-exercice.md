## Classe exercice

### Attributs des exercices

* `this.titre`  
* `this.consigne` : châine de caractères de préférence à l'infinitif 
* `this.consigne_correction` : chaîne de caractères en général vide qui précèdera la correction.
* `this.liste_questions` : liste de chaînes de caractères avec chacune des questions. Chaque question est définie par la méthode this.nouvelle_version puis liste_de_question_to_contenu(this) renseigne this.contenu et this.contenu_correction
* `this.liste_corrections` : idem avec la correction
* `this.contenu` : chaîne de caractères avec tout l'énoncé de l'exercice
* `this.contenu_correction` : chaîne de caractères avec toute la correction de l'exercice
* `this.nb_questions` : nombre de questions par défaut
* `this.nb_cols` : nombre de colonnes pour la sortie LaTeX de l'énoncé (environnement multicols)
* `this.nb_cols_corr` : nombre de colonnes pour la sortie LaTeX de l'énoncé (environnement multicols)
* `this.spacing` : espacement pour la sortie LaTeX de l'énoncé (itemsep pour l'environnement enumerate défini en em)
* `this.spacing_corr` : espacement pour la sortie LaTeX de la correction
* `this.beamer` : booléen pour savoir si la sortie devra être un diaporama beamer
* `this.besoin_formulaire_numerique` : false par défaut pour ne pas ajouter de formulaire qui modifie la valeur de this.sup, sinon `this.besoin_formulaire_numerique = [texte,max,tooltip facultatif];` pour créer un formulaire numérique
* `this.besoin_formulaire_texte = false` par défaut pour ne pas ajouter de formulaire qui modifie la valeur de this.sup, sinon `this.besoin_formulaire_texte = [texte,tooltip];`
* `this.besoin_formulaire_case_a_cocher = false` par défaut pour ne pas ajouter de formulaire qui modifie la valeur de this.sup, sinon `this.besoin_formulaire_case_a_cocher = [texte];`
* `this.consigne_modifiable` : booléen pour déterminer si la consigne est modifiable en ligne
* `this.nb_questions_modifiable` : booléen pour déterminer si le nombre de questions est modifiable en ligne
* `this.nb_cols_modifiable` : booléen pour déterminer si le nombre de colonnes est modifiable en ligne
* `this.nb_cols_corr_modifiable`  : booléen pour déterminer si le nombre de colonnes de la correction est modifiable en ligne
* `this.spacing_modifiable` : booléen pour déterminer si l'espacement est modifiable en ligne
* `this.spacing_corr_modifiable`  : booléen pour déterminer si l'espacement est modifiable en ligne
   	
### Méthode

`this.nouvelle_version = function(){}` c'est dans cette fonction que l'on détermine les valeurs numériques, l'énoncé et la correction d'un exercice.