Un exercice est un objet de la classe exercice. Il a plusieurs attributs (son titre, son énoncé, sa correction...) et une méthode `nouvelle_version()` qui crée un énoncé aléatoire.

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

### Exemple

Voici le code d'un exercice très simple où il faudra ajouter 9 à un entier entre 1 et 99 qui ne soit pas un multiple de 10.

```js
function Ajouter9(){
	Exercice.call(this); // Héritage de la classe Exercice()
	this.titre = "Ajouter 9";
	this.consigne = "Calculer";
	this.nb_questions = 10;
	this.nb_cols = 2;
	this.nb_cols_corr = 2;

	this.nouvelle_version = function(){
		this.liste_questions = []; // Vide la liste de questions
		this.liste_corrections = []; // Vide la liste de questions corrigées

		for (let i = 0, texte, texte_corr, a, b, cpt=0; i < this.nb_questions && cpt<50; ) {
			// on déclare les variables utilisées dans la boucle
			// i correspond au numéro de la question -1
			// cpt est un compteur de fois où on génère une question déjà posées
			// pour éviter une boucle infinie, on limite à 50 le nombre d'essais pour générer une question jamais posée
			a = randint(0,9)*10+randint(1,9)
			// on choisit un nombre au hasard qui a entre 0 et 9 comme chiffre des dizaines et entre 1 et 9 comme chiffre des unités
			texte = `$${a}+9$`
			// énoncé 
			// Rappel ${a} permet de récupérer la valeur de a dans un littéral de gabarit définit entre accents graves
			texte_corr = `$${a}+9=${a+9}$`
			// la correction de la question
			
			if (this.liste_questions.indexOf(texte)==-1){ // Si la question n'a jamais été posée, on en créé une autre
				this.liste_questions.push(texte); // Sinon on enregistre la question dans liste_questions
				this.liste_corrections.push(texte_corr); // On fait pareil pour la correction
				i++; // On passe à la question suivante
			}
			cpt++;	// Sinon on incrémente le compteur d'essai pour avoir une question nouvelle
		}
		liste_de_question_to_contenu(this); // La liste de question et la liste de la correction
		// sont transformés en chaine de caractère (avec une liste HTML ou LaTeX suivant le contexte)
	}
	//this.besoin_formulaire_numerique = ['Niveau de difficulté',3];
	// On aurait pu ajouter un formulaire pour régler le niveau de difficulté à l'aide de l'attribut this.sup
}

```

Le résultat est visible sur <http://coopmaths.fr/exCM005>


### Exercice LaTeX ou exercice HTML ?


Les exercices peuvent être affichés dans le navigateur (sous forme classique <https://coopmaths.fr/mathalea.html> ou en diaporama chronométré <https://coopmaths.fr/cm.html>) ou compiler en pdf à partir des sources en LaTeX (<https://coopmaths.fr/mathalealatex.html>).

Un booléen **sortie_HTML** est défini sur chaque page qui utilise MathALEA car tous les codes LaTeX ne peuvent pas être affichés dans les navigateurs par KaTeX (voir les [limitations](https://katex.org/docs/supported.html)). Suivant la valeur de ce booléen le code LaTeX pourra être différent.

À noter que certains exercices ne sont disponibles que en mode web (ceux qui utilisent de la géométrie dynamique) et d'autres que en mode LaTeX (ceux qui nécessitent des macros comme pour le calcul posé ou les droites graduées).
