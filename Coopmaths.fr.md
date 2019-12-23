[Coopmaths.fr](https://coopmaths.fr) est un site statique généré avec [HUGO](https://gohugo.io).

Le thème défini dans /themes/themecoop reprend des éléments d'interface de [Semantic UI](https://semantic-ui.com).

## Le répertoire /content

La plupart des pages sont de simples fichiers Markdown dans le répertoire /content.

Les métadonnées des pages sont définies au début de chaque fichier Markdown et sont reprises dans le thème utilisé.

    ---
    title: "Calculs niveau 1"
    ref: "6C1"
    niveau: "6e"
    draft: false
    cycle: 3
    description : "Sixième : Additions, soustractions, multiplications et problèmes avec des nombres entiers"
    ---

À l'intérieur de ces fichiers, on peut écrire en HTML et notamment utiliser des éléments d'interface de [Semantic UI](https://semantic-ui.com).

Exemple de titre : 

    <h2 class="ui horizontal divider header">Fiches d'exercices</h2>

Espacement horizontal : 

    <div class="ui hidden divider"></div>
    <div class="ui hidden divider"></div>

Un certains nombre de "raccourcis HTML" sont définis dans /layouts/shortcodes permettant d'écrire : 

    {{< liste >}}
	{{% pdf "Titre" nom_sans_extension %}}
        // crée un lien vers /pdf/nom_sans_extension.pdf
        {{% pdf-corr "Titre" nom_sans_extension %}}
        // crée un lien vers /pdf/nom_sans_extension-corr.pdf
        {{% alea "Titre" "id" %}}
        // créé un lien vers l'exercice id de MathALEA 
        {{% alea_nb "Titre" "id" nb %}}
        // créé un lien vers l'exercice id de MathALEA avec nb questions
        {{% youtube "Titre" "id" %}}
        // créé un lien vers la vidéo id de Youtube en plein écran et en mode de confidentialité avancé 
        {{% url "titre" "url" %}}
        // créé un lien avec l'icône de la planète
        {{% iep "titre" "id" %}}
        // créé un lien vers la bibliothèque hébergé instrumenpoche hébergée par Sésamath
    {{< /liste >}}


## Structure des pages

Dans `/themes/themecoop/layouts/_default` on retrouve la structure complète des pages avec `single.html` pour les pages de contenu et `list.html` pour la page d'accueil.

L'entête et le pied des pages sont dans `/themes/themecoop/layouts/partials`

Les pages alacarte.html et cm.html sont écrites dans `/themes/themecoop/layouts/alacarte/single.html` et `/themes/themecoop/layouts/alacarte/single.html` 

## Le répertoire /static

Dans ce répertoire sont déposés tous les fichiers qui ne sont pas modifiés par HUGO. 

* cm.html pour les exercices sous forme de diaporama avec chronomètre
* exercice.html pour afficher des exercices à données aléatoires (sans l'affichage de la liste de sélection des exercices)
* mathalea.html pour les exercices qui s'affichent directement en ligne avec KaTeX pour les écritures mathématiques et MG32 pour la géométrie dynamique
* mathalealatex.html pour la génération du code LaTeX

À noter que pour ces 3 pages, l'entête et le pied de page ne sont pas générés par HUGO, il faut donc y répercuter manuellement les changements.

## Le répertoire /include 

C'est ici que sont déposés tous les fichiers Javascript et notamment ceux utilisés par MathALEA.

Plusieurs librairies ont été ajoutées : 

- [Algebrite](http://algebrite.org/) MIT license (pour le calcul exact avec les nombres décimaux et le calcul formel).
- [MathGraph32](https://www.mathgraph32.org) développé par Yves Bitton - Licence GNU AGPLv3 (pour les constructions géométriques).
- [Semantic UI](https://semantic-ui.com/) MIT license (pour l'interface utilisateur).
- [KaTeX](https://khan.github.io/KaTeX/) LPPL (pour le rendu LaTeX des exercices en ligne).
- [Dowload.js](http://danml.com/download.html) CCBY2 (pour le téléchargment du fichier LaTeX généré).
- [jQuery](https://jquery.com/) MIT license (pour alléger la programmation).
- [Clipboard.js](https://clipboardjs.com/) MIT license (pour le bouton copier le code LaTeX).
- [prismjs](http://prismjs.com/) MIT license (pour la coloration syntaxique du code LaTeX).
- [Slick](https://kenwheeler.github.io/slick/) MIT license (pour le diaporama).
- [TextFill](https://jquery-textfill.github.io) MIT license (pour adapter la taille de la police dans les diaporamas)

## Génération du site

- Installer HUGO : <https://gohugo.io/getting-started/installing/>
- Lancer un serveur local : `hugo server --disableFastRender --noHTTPCache` (en étant à la racine du répertoire Coopmaths)
- Générer le site : `hugo` (on retrouvera le site généré dans CoopMaths_Public)
