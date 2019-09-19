Vous souhaitez installer air.laclasse.com en local sur votre machine ? Suivez ce tutoriel pas-à-pas.

- [Pré-requis](#pré-requis)
  * [Installation des paquets de base](#Installation-des-paquets-de-base)
  * [Connexion à la base de données](#Connexion-à-la-base-de-données)
- Installation de SPIP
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
