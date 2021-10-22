Vous souhaitez installer air.laclasse.com en local sur votre machine ? Suivez ce tutoriel pas-à-pas.

- [Pré-requis](#pré-requis)
  * [Installation des paquets de base](#Installation-des-paquets-de-base)
  * [Connexion à la base de données](#Connexion-à-la-base-de-données)
- [Installation de SPIP](#Installation-de-SPIP)
- [Installation de air](#Installation-de-air)
  * [Installer le squelette](#Installer-le-squelette)
    + [Pré-requis](#Pré-requis)
    + [Récupérer le code](#Récupérer-le-code)
    + [Préparer son espace de travail](#Préparer-son-espace-de-travail)
    + [Activer le dépôt des modules](#Activer-le-dépôt-des-modules)
    + [Ajouter deux modules d'aide à l'administration](#Ajouter-deux-modules-daide-à-ladministration)
  * [Importer le dump](#Importer-le-dump)
    + [Import de la structure](#Import-de-la-structure)
    + [Importer les images](#Importer-les-images)
    + [Derniers ajustements](#Derniers-ajustements)
- [Options](#Options)
  * [Réglage des liens](#Réglage-des-liens)

# Pré-requis

On part du principe que la machine sera une Ubuntu 18.04 ***à jour***.

## Installation des paquets de base

Installons les paquets de base :

```bash
sudo apt-get install apache2 php7.2 mysql-server php-mysql php-xml php-gd php-xml-htmlsax3 sqlite php-sqlite3 libsqlite3-dev
```

Crééz votre répertoire de travail sur apache.

```bash
sudo mkdir /var/www/html/ccn/air
```

## Connexion à la base de données

Créez un utilisateur mysql avec des droits admin et qui sera dédié à l'utilisation de spip.
Faites-le soit par phpmyadmin (recommandé) soit en ligne de commande.

En ligne de commande :
```bash
sudo mysql
```

```mysql
CREATE USER 'spip'@'localhost' IDENTIFIED WITH mysql_native_password BY 'mot_de_passe_spip';
```
```mysql
GRANT ALL ON *.* TO 'spip'@'localhost';
```

```mysql
exit
```

Quelque soit la méthode choisie, vous pourrez restreindre cet utilisateur aux tables de spip lorsque, un peu plus tard, elles seront créées. 

### Installation de SPIP

Allez sur le site de [SPIP](https://www.spip.net/) et [récupérez](http://www.spip.net/spip-dev/INSTALL/spip_loader.php)
l'installateur. En ligne de commande :

```bash
sudo wget -P /var/www/html/ccn/air/ https://www.spip.net/spip-dev/INSTALL/spip_loader.php
```

Mettez apache en propriétaire du dossier air:

```bash
sudo chown -R www-data:www-data /var/www/html/ccn/air
```



Ouvrez votre navigateur à [cette adresse](http://localhost/ccn/air/spip_loader.php) et laissez-vous porter par les 
instructions.

![Image d'accueil installation de SPIP](https://photos.erasme.org/images/2019/09/19/spip_installation_01.png "Accueil installation de SPIP")

Vous aurez à renseigner votre utilisateur mySQL, puis créer un utilisateur SPIP qui sera l'admin.

À la toute fin, il est possible que vous ayez une erreur sur le htaccess ([Voir](https://github.com/racine-p-a/megatouille/blob/master/logiciels/spip/spip.md#htaccess-inop%C3%A9rant)).

# Installation de air

À présent que SPIP est installé, deux étapes sont à suivre pour installer la CCN :
* installer le squelette
* importer le dump

## Installer le squelette

### Pré-requis

À noter que pour récupérer le code proprement, il est recommandé d'utiliser git.
```bash
sudo apt-get install git
```

### Récupérer le code

Déplacez-vous dans votre répertoire de travail.
```bash
# Pensez à remplacer votre nom d'utilisateur.
cd /home/votreNomUtilisateur/Projets
```

Vous n'avez plus qu'à récupérer les données depuis le git (**vous devez avoir git !**).
```bash
git clone https://github.com/ccnum/plugin_air_laclasse.git air
```

### Préparer son espace de travail

Soyons paresseux : déplaçons directement ces fichiers dans apache :
```bash
sudo mv /home/nomUtilisateur/Projets/ccn/air /var/www/html/ccn/air/squelettes
``` 

Et créons un lien symbolique vers notre espace de travail :
```bash
sudo ln -s /var/www/html/ccn/air/squelettes /home/nomUtilisateur/Projets/ccn/air
```

Félicitations, vous pouvez dès à présent modifier le code directement dans notre espace de travail et cela sera 
immédiatement impacté sur le site en local.

### Activer le dépôt des modules

[Ouvrez l'application dans votre navigateur](http://localhost/ccn/air/ecrire) et connectez-vous avec les pseudo
et mot de passe que vous avez choisi durant l'installation de SPIP.

Une fois connecté, allez dans _Configuration_ -> _Gestion des plugins_ -> _Ajouter des plugins_

Vous devriez avoir un dépôt principal connu mais non importé, il s'agit du dépôt officiel des plugins de SPIP, il
est capital de l'activer pour récupérer automatiquement les dépendances de notre plugin erasme.

![Activation du dépôt officiel de SPIP](https://photos.erasme.org/images/2019/09/19/spip_installation_05_activer_depot_plugins.png)

Vérifiez que le champ **Fichier XML du dépôt** contienne bien l'url du dépôt et cliquez sur _Ajouter_ 

### Ajouter deux modules d'aide à l'administration

Il est vivement conseillé d'ajouter deux modules pour aider à faire des tests et à organiser le site. Il s'agit des modules :
- Duplicator
- Vider rubriques


## Importer le dump

### Import de la structure

Procurez-vous un dump du site courant. Récupérez-le directement sur le site si vous le pouvez
(_-> Maintenance-> Sauvegarder la base_).

Au final, vous devriez avoir un fichier sqlite. Placez-le dans votre _/var/www/html/ccn/air/tmp/dump_ .
Crééz ce dossier si celui-ci n'existe pas.

```bash
sudo mkdir /var/www/html/ccn/air/tmp/dump/
```

Et pensez bien à lui mettre comme propriétaire apache :

```bash
sudo chown -R www-data:www-data /var/www/html/ccn/air/tmp/dump/nom_du_fichier_dump.sqlite
```

Sur votre SPIP fraîchement installé, connectez-vous dans l'[interface](http://localhost/ccn/air/ecrire/) et dirigez-vous
vers la catégorie _->Maintenance -> Restaurer la base_ . Il devrait normalement apparaître :

![Import du dump de SPIP](https://photos.erasme.org/images/2019/09/19/spip_installation_03_import_dump.png "Import du dump de SPIP")

Cochez la checkbox correspondante et _Restaurer la base_ .


### Importer les images

Connectez-vous sur le serveur du site et récupérez le contenu du dossier *IMG/* . Copiez ces images dans votre
répertoire du site ce qui devrait être : */var/www/html/ccn/air/IMG/*

Il est possible que vous ayez besoin, au préalable, de modifier les droits.

```bash
sudo chmod 777 -R /var/www/html/erasme/IMG/
```

Les images sont prêtes, à présent, il faut activer certaines options en admin. Allez dans _Configuration_->_Fonctions 
avancées_. Dans la catégorie **Génération de miniatures des images**, choisissez le mode GD2...

![SPIP activation mode image GD2](https://photos.erasme.org/images/2019/09/19/spip_installation_07_images_activation_GD2.png "SPIP activation mode image GD2")

... et choisissez une taille pour les redimensionnements d'image.

![SPIP taille redimensionnement images](https://photos.erasme.org/images/2019/09/19/spip_installation_08_images_taille_miniature.png "SPIP taille redimensionnement images")

Enfin allez dans la catégorie _Maintenance_->_Vider le cache_. Videz-y les caches.

![SPIP vider cacher images](https://photos.erasme.org/images/2019/09/19/spip_installation_09_vide_cache_images.png "SPIP vider cache images")

Vous pouvez à présent retourner sur le [site public](http://localhost/ccn/air/) et choisissez de *Recalculer cette
page*. **Attention, le chargement sera plus long que d'habitude, SPIP recréera à la volée toutes les miniatures.** 

## Derniers ajustements

Copiez le fichier *mes_options.php.dist* du dépôt dans le répertoire /config du site en le renommant *mes_options.php*.

### Modifier les paramètres de la modalbox

Dans l'interface admin (`/ecrire`), allez dans le menu `Squelettes` puis dans le sous-menu `Boîte Multimédia`.
De nombreuses options sont à modifier ici.

![SPIP CCN AIR configuration mediabox](img/config_mediabox.png "SPIP CCN AIR configuration mediabox")

![SPIP CCN AIR configuration mediabox](img/config_mediabox_2.png "SPIP CCN AIR configuration mediabox")

Voici le contenu textuel des deux premiers pour pouvoir copier/coller facilement :
```text
# En général :
.mediabox
# En galerie :
.script-texte img,#documents_portfolio a[type='image/jpeg'],#documents_portfolio a[type='image/png'],#documents_portfolio a[type='image/gif']
```

Ces configorations de la boîte multimédia sont obligatoires pour permettre le bon fonctionnement des connexions des
utilisateurs.

# Options

## Réglage des liens

Lors de votre navigation sur votre version locale du site, vous vous rendrez bien vite compte que les liens ne
fonctionnent pas. Pour les rendre fonctionnels en dev, vous aurez deux solutions :
- écrire des règles apache
- changer une option dans le panneau d'administration

Nous choisirons la solution de facilité et opterons pour le changement d'option. Direction le panneau admin !
_Configuration_ -> _Configurer les URLs_. Dans la catégorie **Type d’adresses URL**, choisissez l'option
_URLs Simples_. 

![Option des url de SPIP](https://photos.erasme.org/images/2019/09/19/spip_installation_06_activer_option_url.png)
