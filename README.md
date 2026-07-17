# La vie des plantes 

Site vitrine e-commerce réalisé avec WordPress, WooCommerce et Elementor.

## Présentation

La vie des plantes est une entreprise fictive qui vend des kits de plantes à faire pousser, des graines, de la terre, des pots, etc.

## Technologies utilisées

- WordPress
- Thème : Flower Shop Lite
- WooCommerce (partie e-commerce)
- Elementor (constructeur de pages)
- ShopLentor (ex-WooLentor) pour l'affichage des produits
- Contact Form 7 (formulaire de contact)

## Accès à l'administration

- URL admin : `http://localhost/La_vie_des_plantes/wp-admin`
- Identifiant : `admin`
- Mot de passe : `laviedesplantes`

## Pages du site

- **Accueil** : présentation de l'entreprise, bloc héro, sélection de 3 produits, 3 blocs arguments
- **Boutique** : catalogue des produits (WooCommerce)
- **À propos** : présentation de l'entreprise + photo d'équipe
- **Contact** : formulaire de contact + Google Map

## Produits

3 mini kits de plantation biologique "Radis et Capucine" (Tournesol, Coquelicot, Trèfle), 6,90€ chacun, catégorie "Petits pots".

## Captures d'écran

Voir le dossier [`/screens`](./screens) pour les captures d'écran de chaque page du site.

## Base de données

L'export de la base de données se trouve dans le dossier [`/database`](./database) (fichier `.sql`).

### Comment importer le projet

1. Copier tout le contenu du projet dans le dossier `htdocs` de XAMPP (ex : `C:\xampp\htdocs\la_vie_des_plantes`)
2. Créer une base de données nommée `la_vie_des_plantes` dans phpMyAdmin
3. Importer le fichier `database/la_vie_des_plantes.sql` dans cette base via l'onglet "Importer" de phpMyAdmin
4. Créer un fichier `wp-config.php` à partir de `wp-config-sample.php` en renseignant les identifiants de la base de données locale (nom de la base : `la_vie_des_plantes`, utilisateur : `root`, mot de passe : vide par défaut sous XAMPP)
5. Lancer Apache et MySQL depuis XAMPP, puis accéder au site via `http://localhost/la_vie_des_plantes`