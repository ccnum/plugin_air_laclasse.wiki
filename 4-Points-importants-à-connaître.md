# Bascule du mode écriture à publication
1. Changement de mode 
**ATTENTION** Depuis 2021 la manière de faire le changement d'affichage et bascule de fin d'année a changé. Cela se fait depuis le backoffice SPIP en ajoutant ou retirant le mot-clef 'annee_en_ecriture' de la rubrique de l'année en cours
Les informations et manipulation de code citées en dessous sont peut être obsolètes et à vérifier.

2. Publication des nouvelles 
Pour publier les nouvelles terminées, joindre à la rubrique liée à chaque histoire : 
- le pdf de la nouvelle (en tant que document joint)
- l'image de la couverture en tant que logo de la rubrique

# Création d'une nouvelle année

À chaque rentrée scolaire, il faut préparer le site à accueillir une nouvelle année de travaux d'élèves.

Plusieurs choses sont à préparer :
- changer les options de début/fin d'année dans le fichier ~/thematiques.laclasse.com/www/sites/air.laclasse.com/config/mes_options.php
- dans l'interface privée du site, dupliquez la rubrique modèle et renommez ce duplicatum avec l'année courante.
- changer l'année du forum
- changer annuellement le lien espace doc
- mettre à jour le prologue et le mot de présentation
- importer les comptes des nouveaux participants et attribuer les droits des participants sur les nouvelles du chapitre 2
- renseigner les auteurs de chaque chapitre sur toutes les nouvelles
- publier le texte du chapitre 1 sur l'article "1/Titre du chapitre" de chaque nouvelle de l'année XXXX

 
## Modifier *mes_fonctions.php*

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

## Changer l'année par défaut sur la page d'accueil

Si cela a été oublié durant la mise en place de la nouvelle année, vous pouvez modifier l'année par défaut en modifiant le fichier ~/- changer les options de début/fin d'année dans le fichier ```~/thematiques.laclasse.com/www/sites/air.laclasse.com/config/mes_options.php```

Deux modifications d'année doivent être apportées.



## Nouvel utilisateur

Typiquement, vous aurez des utilisateurs d'autres CCN inconnus sur air mais qui veulent s'y connecter.

Allez dans l'interface d'[administration des visiteurs](https://air.laclasse.com/ecrire/?exec=visiteurs), cherchez dans la liste de visiteurs s'y trouvant la personne que vous souhaitez ajouter. Cliquez sur son utilisateur et modifiez-le à votre guise (changement de statut le plus souvent).

## Nouveau forum

Le forum inhérent à chaque année est créé grâce à l'article XXXX-XXXX (années) à la racine de chaque rubrique annuelle XXXX (année)

## Le nouveau prologue et le mot de présentation

Le prologue inhérent à chaque année est créé grâce à l'article Prologue à la racine de chaque rubrique annuelle XXXX (année).
Le mot de présentation inhérent à chaque année est créé grâce à l'article Présentation à la racine de chaque rubrique annuelle XXXX (année). Il convient de renseigner le texte de présentation et d'ajouter l'image de l'auteur en logo d'article.

Le prologue ne s'affiche sur l'interface publique que si le mot de présentation a été publié.

## Liens espace doc

Dans le pied de page du site se trouve un lien *Espace doc*, son url doit être modifiée chaque année (url donnée par Hélène).

La modification se fait dans le fichier _air/footer.html_.

## Importer les comptes des nouveaux participants et attribuer les droits des participants sur les nouvelles du chapitre 2

Se connecter sur le compte Laclasse.com de chaque nouveau participant, aller sur la tuile "CCN" puis sur la tuile "AIR". Le compte est alors créé automatiquement sur le site AIR avec un profil de visiteur. 

Sur l'interface privée du site AIR, se rendre sur la rubrique "Edition" > "auteurs" > lien "Afficher les visiteurs" et modifier le compte pour donner un droit d'administrateur restreint sur la rubrique de la nouvelle pour laquelle il doit écrire le chapitre 2, renommer la "signature" avec le nom de l'auteur ou le nom du collège et joindre le picto d'une même couleur pour les auteurs d'un même collège en logo d'auteur.

Pour les enseignants qui ont déjà participé au projet AIR, leur compte existe déjà sur le site AIR mais il faut supprimer les droits sur l'ancienne nouvelle  et restreindre les accès sur la nouvelle sur laquelle chacun travaillera.

## Renseigner les auteurs de chaque chapitre sur toutes les nouvelles

Les articles de 5 chapitres inhérents à chaque nouvelle sont créés grâce aux articles "X(chapitre)-Titre du chapitre à la racine de chaque rubrique de nouvelle (X(nouvelle).Histoire X), elle-mêmes à la racine de la rubrique annuelle XXXX (année).

Sur les articles des 5 chapitres des 11 nouvelles de l'année, il faut retirer l'auteur par défaut et ajouter les comptes de chaque professeur en charge de la publication du chapitre correspondant.

## Publier le texte du chapitre 1

Publier le texte du chapitre 1 de l'auteur dans la case "descriptif rapide" et le texte de la fiche script dans le cadre "Texte" et joindre les documents éventuels de la fiche script en document joint à cet article.