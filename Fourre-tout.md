## Bibliothèque de sons :
* http://forum.cineastes.com/son-f99/ou-trouver-des-sons-t2086.html
* http://www.universal-soundbank.com/

***

## Idées futures :

* Menu "interface" permettant de choisir entre plusieurs interface exemple "globale" (interface actuelle avec tout les module), "Sons uniquement": juste les 2 widget de son, Sans son: les 4 autre widgets, etc.
* option "répetition" pour la musique d'ambiance
* ouverture de "fichier récent"
* touche "+" et "Enter"
* éditeur de systèmes de règles
* Pré-remplissage de certaines caractéristiques en spécifiant le système de règle
* possibilité de mettre des PNJ dans l'arbre de plan de scénario
* filtres dans les TreeWidget, pour n'afficher que certains items (non finis, par exemple)
* possibilité de laisser le logiciel gérer l'état des items dans le cas de la musique et les sons (joué, en cours, impossible à jouer)
   * pour la musique, possibilité de sélectionner plusieurs musiques et le moteur les met en `unchecked` et au fur et à mesure qu'il les joue, les met en success ou failure selon qu'il arrive à lire ou pas
* explorateur d'image pour montrer aux joueurs
* mieux gérer les dépendances pour accélérer la compilation (pas besoin de Qt4 pour compiler Item.cpp)
* historique des modifications et possibilité d'annuler et de refaire
* possibilité de choisir les modules affiché dans la fenêtre GM-assistant, possibilité d'onglet, possibilité de changer la taille des modules
* lecture/écriture d'un fichier de configuration dans lequel on stocke le fichier ouvert la dernière fois qu'on a quitté, les préférences, _etc_.
* possibilité d'utiliser des skins (proposé par Bic) (long terme)
* calcul de la durée des morceaux à l'ajout dans la liste et non pas à la lecture
* liste des fichiers ouverts récemment (lié au fichier de configuration) + recharger
* ajouter des raccourcis clavier pour les QCustom***Widgets
* fichier de sauvegarde (on stocke la version précédente dans un autre fichier avant d'écraser un fichier)
* menu permettant de choisir la langue de l'interface
* possibilité de dilater ou compresser un arbre en un seul clic ou touche
* pour l'équipement des persos, etc., prévoir un système d'onglets pour le bloc-notes avec un onglet par perso plus un général
* possibilité de déplacer les personnages et les compétences dans le QCustomTableWidget
* drag & drop entre widgets (déplacement et copie)
* penser à mettre des statusTips partout (y compris les menus des QCustom****Widgets)
* griser les actions impossibles dans les menus
* auto-défilement de l'intérieur des widgets
* possibilité d'ajouter une colonne dans le Tree scénario pour la page de l'évènement (en cas de scénario sorti d'un livre)
* faire briller le menu adapté en cas d'utilisation de raccourcis clavier, permet de s'assurer de la prise en compte du raccourcis
* menu "langue de l'interface"
* lors de l'édition de quelque chose à l'aide d'une fenêtre de dialogue, préremplir la fenêtre
* afficher la durée des SoundItems dans les QCustomTreeWidgets
* sauvegarder dans une archive qui contient le fichier XML et les données (images, sons, etc...) pour la portabilité des fichiers .gma
* ouvrir un fichier gma en cliquant dessus (et en ligne de commande)
* modèles de jeu, en particulier pour ne pas avoir à recréer toutes les compétences à chaque jeu
* pouvoir importer des personnages d'un autre fichier (PJ en particulier)
* configure : tester tous les pré-requis d'un coup ?
* ajouter une action pour lire les sons et les images dans les menus popup
* Nouveau widget de combat affichant les personnages par ordre d'initiative, autant de fois qu'ils ont d'action, avec leurs PV
* fenêtre indépendante permettant de lancer des dés, sans tenir compte du système de règle
* couleur d'arrière-plan pour les PictureItems
* ajouter des filtres de dissimulation sur une image, par exemple une liste de filtre activable
* Suivi de campagne, par exemple :
    * nouveau type de fichier : .gmc qui serait une archive contenant les données (son, musique, image, etc.) et les .gma de chaque scénario
    * un nouveau menu déroulant (barre de fichier) qui propose d'afficher les anciens scénarii
    * un nouvel onglet "note" qui serait mutualisé entre tout les scénarii.
    * présence d'un format de stockage de l'ordre des scénarii
* En cas de non "trouvage" du fichier image : affichage d'une image "fichier introuvable"