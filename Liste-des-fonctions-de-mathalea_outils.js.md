## Functions

<dl>
<dt><a href="#liste_de_question_to_contenu">liste_de_question_to_contenu(argument)</a></dt>
<dd><p>Utilise this.liste_questions et this.liste_corrections pour remplir this.contenu et this.contenu_correction</p>
<p>La liste des questions devient une liste HTML ou LaTeX avec html_enumerate() ou tex_enumerate()</p>
</dd>
<dt><a href="#liste_de_question_to_contenu_sans_numero">liste_de_question_to_contenu_sans_numero(argument)</a></dt>
<dd><p>Utilise this.liste_questions et this.liste_corrections pour remplir this.contenu et this.contenu_correction</p>
<p>La liste des questions devient une liste HTML ou LaTeX avec html_ligne() ou tex_paragraphe()</p>
</dd>
<dt><del><a href="#mg32_to_contenu">mg32_to_contenu(argument)</a></del></dt>
<dd><p>Utilise this.liste_questions et this.liste_corrections pour remplir this.contenu et this.contenu_correction</p>
<p>La liste des questions devient une liste HTML ou LaTeX avec html_ligne() </p>
<p><strong>Doit être remplacée par liste_de_question_to_contenu()</strong></p>
</dd>
<dt><a href="#creer_couples">creer_couples(E1, E2, nombre_de_couples_min)</a></dt>
<dd><p>Créé tous les couples possibles avec un élément de E1 et un élément de E2.
L&#39;ordre est pris en compte, donc on pourra avoir (3,4) et (4,3).
Si le nombre de couples possibles est inférieur à nombre_de_couples_min alors
    on concatène 2 fois la même liste mais avec des ordres différents.</p>
</dd>
<dt><a href="#randint">randint(min, max, liste)</a></dt>
<dd><p>Choisit un nombre au hasard entre min et max sans appartenir à liste_a_eviter.</p>
</dd>
<dt><a href="#enleve_element">enleve_element(liste, element)</a></dt>
<dd><p>Enlève toutes les occurences d&#39;un élément d&#39;un tableau donné</p>
</dd>
<dt><a href="#choice">choice(liste)</a></dt>
<dd><p>Retourne un élément au hasard de la liste</p>
</dd>
<dt><a href="#range1">range1(max, liste)</a></dt>
<dd><p>Créé un tableau avec toutes les valeurs de 1 à max sauf celle de la liste à éviter</p>
</dd>
<dt><a href="#compare_fractions">compare_fractions()</a></dt>
<dd><p>Fonction de comparaison à utiliser avec tableau.sort(compare_fractions)</p>
<p>Le tableau doit être du type [[num,den],[num2,den2]]</p>
</dd>
<dt><a href="#ecriture_nombre_relatif">ecriture_nombre_relatif()</a></dt>
<dd><p>Ajoute les parenthèses et le signe</p>
</dd>
<dt><a href="#ecriture_algebrique">ecriture_algebrique()</a></dt>
<dd><p>Ajoute le + devant les nombres positifs</p>
</dd>
<dt><a href="#ecriture_parenthese_si_negatif">ecriture_parenthese_si_negatif()</a></dt>
<dd><p>Ajoute des parenthèses aux nombres négatifs</p>
</dd>
<dt><a href="#signe">signe()</a></dt>
<dd><p>Retourne le signe d&#39;un nombre</p>
</dd>
<dt><a href="#somme_des_chiffre">somme_des_chiffre()</a></dt>
<dd><p>Retourne un string avec la somme des chiffres</p>
</dd>
<dt><a href="#arrondi">arrondi()</a></dt>
<dd><p>Retourne l&#39;arrondi (par défaut au centième près)</p>
</dd>
<dt><a href="#abs">abs()</a></dt>
<dd></dd>
<dt><a href="#arrondi_virgule">arrondi_virgule()</a></dt>
<dd><p>Retourne un arrondi sous la forme d&#39;un string avec une virgule comme séparateur décimal</p>
</dd>
<dt><a href="#pgcd">pgcd()</a></dt>
<dd></dd>
<dt><a href="#ppcm">ppcm()</a></dt>
<dd></dd>
<dt><a href="#fraction_simplifiee">fraction_simplifiee()</a></dt>
<dd><p>Retourne le numérateur et le dénominateur de la fraction passée en argument sous la forme (numérateur,dénominateur)réduite au maximum dans un tableau [numérateur,dénominateur]</p>
</dd>
<dt><a href="#tex_fraction_reduite">tex_fraction_reduite()</a></dt>
<dd></dd>
<dt><a href="#calcul">calcul()</a></dt>
<dd><p>Utilise Algebrite pour s&#39;assurer qu&#39;il n&#39;y a pas d&#39;erreur dans les calculs avec des décimaux</p>
</dd>
<dt><a href="#tex_nombrec">tex_nombrec()</a></dt>
<dd><p>Utilise Algebrite pour s&#39;assurer qu&#39;il n&#39;y a pas d&#39;erreur dans les calculs avec des décimaux et retourne un string avec la virgule comme séparateur décimal</p>
</dd>
<dt><a href="#somme_des_termes_par_signe">somme_des_termes_par_signe()</a></dt>
<dd></dd>
<dt><a href="#polygone">polygone()</a></dt>
<dd><p>Créé un string de nbsommets caractères dans l&#39;ordre alphabétique et en majuscule</p>
</dd>
<dt><a href="#lettre_depuis_chiffre">lettre_depuis_chiffre()</a></dt>
<dd></dd>
<dt><a href="#lettre_minuscule_depuis_chiffre">lettre_minuscule_depuis_chiffre()</a></dt>
<dd></dd>
<dt><a href="#minToHoraire">minToHoraire()</a></dt>
<dd></dd>
<dt><a href="#minToHour">minToHour()</a></dt>
<dd></dd>
<dt><a href="#prenomF">prenomF()</a></dt>
<dd></dd>
<dt><a href="#prenomM">prenomM()</a></dt>
<dd></dd>
<dt><a href="#prenom">prenom()</a></dt>
<dd></dd>
<dt><a href="#tex_enumerate">tex_enumerate()</a></dt>
<dd></dd>
<dt><a href="#tex_enumerate_sans_numero">tex_enumerate_sans_numero()</a></dt>
<dd></dd>
<dt><a href="#tex_paragraphe">tex_paragraphe()</a></dt>
<dd></dd>
<dt><a href="#html_enumerate">html_enumerate()</a></dt>
<dd></dd>
<dt><a href="#html_ligne">html_ligne()</a></dt>
<dd></dd>
<dt><a href="#tex_multicols">tex_multicols()</a></dt>
<dd></dd>
<dt><a href="#html_consigne">html_consigne()</a></dt>
<dd></dd>
<dt><a href="#tex_consigne">tex_consigne()</a></dt>
<dd></dd>
<dt><a href="#tex_nombre">tex_nombre()</a></dt>
<dd></dd>
<dt><a href="#mise_en_evidence">mise_en_evidence()</a></dt>
<dd><p>Met en couleur verte si sortie HTML et en rouge si sortie PDF</p>
</dd>
<dt><a href="#tex_prix">tex_prix()</a></dt>
<dd><p>Pour bien afficher les centimes avec 2 chiffres après la virgule</p>
</dd>
<dt><a href="#nombre_de_chiffres_dans_la_partie_decimale">nombre_de_chiffres_dans_la_partie_decimale()</a></dt>
<dd></dd>
<dt><a href="#tex_prix_euros">tex_prix_euros()</a></dt>
<dd><p>Pour écrire €/kg et bien mettre la virgule comme séparateur décimal</p>
</dd>
<dt><a href="#tex_fraction_signe">tex_fraction_signe()</a></dt>
<dd><p>Écrit une fraction avec - devant si a ou b est négatif</p>
</dd>
<dt><a href="#tex_fraction_parentheses">tex_fraction_parentheses()</a></dt>
<dd><p>Met des parenthèses si besoin pour inclure une fraction dans une expresion en fonction du signe</p>
</dd>
<dt><a href="#tex_fraction">tex_fraction()</a></dt>
<dd><p>Écrit une fraction</p>
</dd>
<dt><a href="#tex_fraction_box">tex_fraction_box()</a></dt>
<dd><p>Écrit une fraction dans une boite pour faciliter l&#39;alignement</p>
</dd>
<dt><a href="#tex_texte">tex_texte()</a></dt>
<dd><p>Écrit du texte en mode mathématiques</p>
</dd>
<dt><a href="#itemize">itemize()</a></dt>
<dd></dd>
<dt><a href="#MG32_modifie_figure">MG32_modifie_figure()</a></dt>
<dd></dd>
<dt><a href="#MG32_modifie_toutes_les_figures">MG32_modifie_toutes_les_figures()</a></dt>
<dd></dd>
<dt><a href="#MG32_ajouter_figure">MG32_ajouter_figure()</a></dt>
<dd></dd>
<dt><a href="#MG32_tracer_toutes_les_figures">MG32_tracer_toutes_les_figures()</a></dt>
<dd><p>Pour chaque figure on récupère une promesse de chargement, 
on lance tout en parallèle, 
et quand toutes seront résolues on continue</p>
</dd>
</dl>

<a name="liste_de_question_to_contenu"></a>

## liste\_de\_question\_to\_contenu(argument)
Utilise this.liste\_questions et this.liste\_corrections pour remplir this.contenu et this.contenu_correction

La liste des questions devient une liste HTML ou LaTeX avec html\_enumerate() ou tex\_enumerate()

**Kind**: global function  
**Author**: Rémi Angot  

| Param | Type |
| --- | --- |
| argument | <code>exercice</code> | 

<a name="liste_de_question_to_contenu_sans_numero"></a>

## liste\_de\_question\_to\_contenu\_sans\_numero(argument)
Utilise this.liste\_questions et this.liste\_corrections pour remplir this.contenu et this.contenu_correction

La liste des questions devient une liste HTML ou LaTeX avec html\_ligne() ou tex\_paragraphe()

**Kind**: global function  
**Author**: Rémi Angot  

| Param | Type |
| --- | --- |
| argument | <code>exercice</code> | 

<a name="mg32_to_contenu"></a>

## ~~mg32\_to\_contenu(argument)~~
***Deprecated***

Utilise this.liste\_questions et this.liste\_corrections pour remplir this.contenu et this.contenu_correction

La liste des questions devient une liste HTML ou LaTeX avec html\_ligne() 

**Doit être remplacée par liste_de_question_to_contenu()**

**Kind**: global function  
**Author**: Rémi Angot  

| Param | Type |
| --- | --- |
| argument | <code>exercice</code> | 

<a name="creer_couples"></a>

## creer\_couples(E1, E2, nombre_de_couples_min)
Créé tous les couples possibles avec un élément de E1 et un élément de E2.
L'ordre est pris en compte, donc on pourra avoir (3,4) et (4,3).
Si le nombre de couples possibles est inférieur à nombre_de_couples_min alors
	on concatène 2 fois la même liste mais avec des ordres différents.

**Kind**: global function  
**Author**: Rémi Angot  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| E1 | <code>liste</code> |  | Liste |
| E2 | <code>liste</code> |  | Liste |
| nombre_de_couples_min | <code>int</code> | <code>10</code> | Nombre de couples souhaités |

<a name="randint"></a>

## randint(min, max, liste)
Choisit un nombre au hasard entre min et max sans appartenir à liste\_a\_eviter.

**Kind**: global function  
**Source**: https://gist.github.com/pc035860/6546661  
**Author**: Rémi Angot  

| Param | Type | Description |
| --- | --- | --- |
| min | <code>int</code> |  |
| max | <code>int</code> |  |
| liste | <code>liste</code> | Tous les éléments que l'on souhaite supprimer |

**Example**  
```js
// Renvoit 1, 2 ou 3
randint(1,3)
```
**Example**  
```js
// Renvoit -1 ou 1
randint(-1,1,[0])
```
<a name="enleve_element"></a>

## enleve\_element(liste, element)
Enlève toutes les occurences d'un élément d'un tableau donné

**Kind**: global function  
**Author**: Rémi Angot  

| Param |
| --- |
| liste | 
| element | 

<a name="choice"></a>

## choice(liste)
Retourne un élément au hasard de la liste

**Kind**: global function  
**Author**: Rémi Angot  

| Param | Type |
| --- | --- |
| liste | <code>liste</code> | 

**Example**  
```js
// Renvoit 1, 2 ou 3
choice[(1,2,3)]
```
**Example**  
```js
// Renvoit Rémi ou Léa
choice(['Rémi','Léa'])
```
<a name="range1"></a>

## range1(max, liste)
Créé un tableau avec toutes les valeurs de 1 à max sauf celle de la liste à éviter

**Kind**: global function  
**Author**: Rémi Angot  

| Param | Type | Description |
| --- | --- | --- |
| max | <code>int</code> |  |
| liste | <code>liste</code> | valeurs à éviter |

<a name="compare_fractions"></a>

## compare\_fractions()
Fonction de comparaison à utiliser avec tableau.sort(compare_fractions)

Le tableau doit être du type [[num,den],[num2,den2]]

**Kind**: global function  
**Author**: Rémi Angot  
<a name="ecriture_nombre_relatif"></a>

## ecriture\_nombre\_relatif()
Ajoute les parenthèses et le signe

**Kind**: global function  
**Auteur**: Rémi Angot  
**Example**  
```js
//(+3) ou (-3)
```
<a name="ecriture_algebrique"></a>

## ecriture\_algebrique()
Ajoute le + devant les nombres positifs

**Kind**: global function  
**Auteur**: Rémi Angot  
**Example**  
```js
//+3 ou -3
```
<a name="ecriture_parenthese_si_negatif"></a>

## ecriture\_parenthese\_si\_negatif()
Ajoute des parenthèses aux nombres négatifs

**Kind**: global function  
**Auteur**: Rémi Angot  
**Example**  
```js
// 3 ou (-3)
```
<a name="signe"></a>

## signe()
Retourne le signe d'un nombre

**Kind**: global function  
**Auteur**: Rémi Angot  
**Example**  
```js
// + ou -
```
<a name="somme_des_chiffre"></a>

## somme\_des\_chiffre()
Retourne un string avec la somme des chiffres

**Kind**: global function  
**Auteur**: Rémi Angot  
**Example**  
```js
somme_des_chiffres(123)
// 6
```
<a name="arrondi"></a>

## arrondi()
Retourne l'arrondi (par défaut au centième près)

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="abs"></a>

## abs()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="arrondi_virgule"></a>

## arrondi\_virgule()
Retourne un arrondi sous la forme d'un string avec une virgule comme séparateur décimal

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="pgcd"></a>

## pgcd()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="ppcm"></a>

## ppcm()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="fraction_simplifiee"></a>

## fraction\_simplifiee()
Retourne le numérateur et le dénominateur de la fraction passée en argument sous la forme (numérateur,dénominateur)réduite au maximum dans un tableau [numérateur,dénominateur]

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="tex_fraction_reduite"></a>

## tex\_fraction\_reduite()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="calcul"></a>

## calcul()
Utilise Algebrite pour s'assurer qu'il n'y a pas d'erreur dans les calculs avec des décimaux

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="tex_nombrec"></a>

## tex\_nombrec()
Utilise Algebrite pour s'assurer qu'il n'y a pas d'erreur dans les calculs avec des décimaux et retourne un string avec la virgule comme séparateur décimal

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="somme_des_termes_par_signe"></a>

## somme\_des\_termes\_par\_signe()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="polygone"></a>

## polygone()
Créé un string de nbsommets caractères dans l'ordre alphabétique et en majuscule

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="lettre_depuis_chiffre"></a>

## lettre\_depuis\_chiffre()
**Kind**: global function  
**Auteur**: Rémi Angot  
**Example**  
```js
// 1->A ; 2->B...
```
<a name="lettre_minuscule_depuis_chiffre"></a>

## lettre\_minuscule\_depuis\_chiffre()
**Kind**: global function  
**Auteur**: Rémi Angot  
**Example**  
```js
// 1->a ; 2->b...
```
<a name="minToHoraire"></a>

## minToHoraire()
**Kind**: global function  
**Auteur**: Rémi Angot  
**Example**  
```js
//0h24 est accepté
```
<a name="minToHour"></a>

## minToHour()
**Kind**: global function  
**Auteur**: Rémi Angot  
**Example**  
```js
//on écrira 24 minutes plutôt que 0h24
```
<a name="prenomF"></a>

## prenomF()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="prenomM"></a>

## prenomM()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="prenom"></a>

## prenom()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="tex_enumerate"></a>

## tex\_enumerate()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="tex_enumerate_sans_numero"></a>

## tex\_enumerate\_sans\_numero()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="tex_paragraphe"></a>

## tex\_paragraphe()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="html_enumerate"></a>

## html\_enumerate()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="html_ligne"></a>

## html\_ligne()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="tex_multicols"></a>

## tex\_multicols()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="html_consigne"></a>

## html\_consigne()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="tex_consigne"></a>

## tex\_consigne()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="tex_nombre"></a>

## tex\_nombre()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="mise_en_evidence"></a>

## mise\_en\_evidence()
Met en couleur verte si sortie HTML et en rouge si sortie PDF

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="tex_prix"></a>

## tex\_prix()
Pour bien afficher les centimes avec 2 chiffres après la virgule

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="nombre_de_chiffres_dans_la_partie_decimale"></a>

## nombre\_de\_chiffres\_dans\_la\_partie\_decimale()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="tex_prix_euros"></a>

## tex\_prix\_euros()
Pour écrire €/kg et bien mettre la virgule comme séparateur décimal

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="tex_fraction_signe"></a>

## tex\_fraction\_signe()
Écrit une fraction avec - devant si a ou b est négatif

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="tex_fraction_parentheses"></a>

## tex\_fraction\_parentheses()
Met des parenthèses si besoin pour inclure une fraction dans une expresion en fonction du signe

**Kind**: global function  
**Auteur**: Jean-Claude Lhote  
<a name="tex_fraction"></a>

## tex\_fraction()
Écrit une fraction

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="tex_fraction_box"></a>

## tex\_fraction\_box()
Écrit une fraction dans une boite pour faciliter l'alignement

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="tex_texte"></a>

## tex\_texte()
Écrit du texte en mode mathématiques

**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="itemize"></a>

## itemize()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="MG32_modifie_figure"></a>

## MG32\_modifie\_figure()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="MG32_modifie_toutes_les_figures"></a>

## MG32\_modifie\_toutes\_les\_figures()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="MG32_ajouter_figure"></a>

## MG32\_ajouter\_figure()
**Kind**: global function  
**Auteur**: Rémi Angot  
<a name="MG32_tracer_toutes_les_figures"></a>

## MG32\_tracer\_toutes\_les\_figures()
Pour chaque figure on récupère une promesse de chargement, 
on lance tout en parallèle, 
et quand toutes seront résolues on continue

**Kind**: global function  
**Auteur**: Rémi Angot  
