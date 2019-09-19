# Création d'une nouvelle année

À chaque rentrée scolaire, il faut préparer le site à accueillir une nouvelle année de travaux d'élèves.

Plusieurs choses sont à préparer :
- changer les options de début/fin d'année dans le fichier mes_options.php
- dans l'interface privée du site, dupliquez la rubrique modèle et renommez ce duplicatum avec l'année courante.
- changer l' année du forum
- changer annuellement le lien espace doc
- mettre à jour le prologue et le mot de présentation
- importer les comptes des nouveaux participants
- attribuer les droits aux participants sur les nouvelles du chapitre 2
- renseigner les auteur de chaque chapitre sur toutes les nouvelles

## Modifier *mes_options.php*

```php
// Si balise_FIN_dist = false -> affichage de la grille sur la page d'accueil
// Si balise_FIN_dist = true -> affichage des couvertures et liens pdf sur la page d'accueil

function balise_FIN_dist($p) {
        $p->code = "'true'";
       return $p;
}

// Si balise_LECTURE_dist = false -> les textes sont masqués dans la vue lecture
// Si balise_LECTURE_dist = true -> les textes sont affichés dans la vue lecture

function balise_LECTURE_dist($p) {
        $p->code = "'true'";
       return $p;
}
```

## Nouveau forum

Le forum inhérent à chaque année est créé grâce à l'article XXXX-XXXX (années) à la racine de chaque rubrique annuelle XXXX (année)

##  Mettre à jour le prologue et le mot de présentation

Le prologue inhérent à chaque année est créé grâce à l'article Prologue à la racine de chaque rubrique annuelle XXXX (année).
Le mot de présentation inhérent à chaque année est créé grâce à l'article Présentation à la racine de chaque rubrique annuelle XXXX (année). Il convient de renseigner le texte de présentation et d'ajouter l'image de l'auteur en logo d'article.

## Liens espace doc

Dans le pied de page du site se trouve un lien *Espace doc*, son url doit être modifiée chaque année (url donnée par Hélène).

La modification se fait dans le fichier _air/footer.html_.

## Importer les comptes des nouveaux participants