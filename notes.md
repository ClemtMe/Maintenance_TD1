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

J'ai changé la version de twig 1 à 3.* et d'eloquent 4 à 5.*
J'ai déplacé les fichiers d'initialisation de la bdd pour les lancer lors de la création du container
J'ai mis à jour l'appel à Twig dans l'index.php ainsi que dans tous les controlleurs


TODO List des amélioration à faire:
- Faire des .example pour les fichiers de config (~10min) Impact: faible
- Renommer les noms de fichiers et variables avec convention de nommage (~1h) Impact: fort
- Ranger les fichiers source dans un sous répertoire src et dans un dossier public (~2h) Impact: moyen
- Installer des linters + baseline (~1h) Impact: moyen
- Interdire l'accès à tous les autres fichiers qui ne sont pas dans le dossier public (~30min) Impact: moyen
- Mettre à jour les framework et dépendances dans une version stable (~7h) Impact: fort
- Versionner un composer.lock pour avoir les vraies versions (~10min) Impact: faible
- Déplacer la définition des routes ailleurs que dans l'index et faire un bootstrap (~1h) impact: moyen
- Gestion des erreurs (~7h) impact: fort
- Documenter les endpoints (~3h) Impact: faible
- Installer phpunit et écrire des tests unitaires pour les fonctionnalités métiers (~7h) impact: moyen
- Automatiser les test et faire une CI github (~4h) impact: faible
- Écrire un readme pour expliquer le projet, comment l'installer, comment y contribuer, etc (~5h) impact: faible

