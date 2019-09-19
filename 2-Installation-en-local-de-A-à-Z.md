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
- Options
- Modules supplémentaires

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

Il est vivement conseillé d'ajouter deux modules pour aider à faire des tests et à organiser le site. IL s'agit des modules :
- Duplicator
- Vider rubriques


## Importer le dump