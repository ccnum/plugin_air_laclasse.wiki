# Création d'une nouvelle année

À chaque rentrée scolaire, il faut préparer le site à accueillir une nouvelle année de travaux d'élèves.

Plusieurs choses sont à préparer côté dév :
- changer les options de début/fin d'année dans le fichier mes_options.php
- dans l'interface privée du site, dupliquez la rubrique modèle et renommez ce duplicatum avec l'année courante.
- changer l' année du forum
- changer annuellement lien espace doc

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

## Liens espace doc

Dans le pied de page du site se trouve un lien *Espace doc*, son url doit être modifiée chaque année (url donnée par Hélène).

La modification se fait dans le fichier _air/footer.html_.