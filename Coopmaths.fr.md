[Coopmaths.fr](https://coopmaths.fr) est un site statique généré avec [HUGO](https://gohugo.io).

## Le répertoire /content

La plupart des pages sont de simples fichiers Markdown définies dans /content.

Les métadonnées des pages sont définies au début de chaque fichier Markdown et sont reprises dans le thème utilisé.

    ---
    title: "Calculs niveau 1"
    ref: "6C1"
    niveau: "6e"
    draft: false
    cycle: 3
    description : "Sixième : Additions, soustractions, multiplications et problèmes avec des nombres entiers"
    ---

À l'intérieur de ces fichiers, on peut écrire en HTML et notamment utiliser des éléments d'interface de [Semantic UI](https://semantic-ui.com)

Exemple de titre : 

    <h2 class="ui horizontal divider header">Fiches d'exercices</h2>

Espacement horizontal : 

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



