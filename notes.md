Languages utilisés : Php, js, SCSS, CSS, Twig, DockerFile
Framework utilisés : Slim, Twig, Eloquent
But général de l'application : API web pour géré des annonces
Ce qu'il faut faire pour faire marcher l'application :
- Installer un serveur de base de donnée et executer les script pour creer les tables et inserer les données (fichiers .sql)
- Build l'image docker
- Installer les dépendances composer avec le conteneur docker
- Creer un fichier .ini avec les infos sur le serveur de bdd
- Faire un fichier .env avec les variables d'env pour le compose
- Lancer le compose

J'ai changé la version de twig et d'eloquent
J'ai déplacé les fichiers d'initialisation de la bdd pour les lancer lors de la création du container
J'ai mis à jour l'appel à Twig dans l'index.php ainsi que dans tous les controlleurs