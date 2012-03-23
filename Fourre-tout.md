## Bibliothèques de données libres :
### Sons :
* http://www.freesound.org (certaines sont CC0 = domaine public)

### Images :
* http://openclipart.org (CC0)

***

## Idées futures :

* éditeur de systèmes de règles
* Pré-remplissage de certaines caractéristiques en spécifiant le système de règle
* possibilité de mettre des PNJ dans l'arbre de plan de scénario
* cliquer sur un soundItem ou un CharacterItem le rajoute dans la liste correspondante (et le joue dans le cas d'un son)
* filtres dans les TreeWidget, pour n'afficher que certains items (non finis, par exemple)
* raccourcis pour changer rapidement l'état des items
* possibilité de laisser le logiciel gérer l'état des items dans le cas de la musique et les sons (joué, en cours, impossible à jouer)
   * pour la musique, possibilité de sélectionner plusieurs musiques et le moteur les met en `unchecked` et au fur et à mesure qu'il les joue, les met en success ou failure selon qu'il arrive à lire ou pas
* historique des modifications et possibilité d'annuler et de refaire
* possibilité de choisir les modules affiché dans la fenêtre GM-assistant, possibilité d'onglet, possibilité de changer la taille des modules
* possibilité d'utiliser des skins (proposé par Bic) (long terme)
* fichier de sauvegarde (on stocke la version précédente dans un autre fichier avant d'écraser un fichier)
* menu permettant de choisir la langue de l'interface
* possibilité de dilater ou compresser un arbre en un seul clic ou touche
* pour l'équipement des persos, etc., prévoir un système d'onglets pour le bloc-notes avec un onglet par perso plus un général
* possibilité de déplacer les personnages et les compétences dans le QCustomTableWidget
* drag & drop entre widgets (déplacement et copie)
* auto-défilement de l'intérieur des widgets
* possibilité d'ajouter une colonne dans le Tree scénario pour la page de l'évènement (en cas de scénario sorti d'un livre)
* faire briller le menu adapté en cas d'utilisation de raccourcis clavier, permet de s'assurer de la prise en compte du raccourcis
* lors de l'édition de quelque chose à l'aide d'une fenêtre de dialogue, préremplir la fenêtre
* afficher la durée des SoundItems dans les QCustomTreeWidgets
* ouvrir un fichier gma en cliquant dessus (et en ligne de commande)
* modèles de jeu, en particulier pour ne pas avoir à recréer toutes les compétences à chaque jeu
* pouvoir importer des personnages d'un autre fichier (PJ en particulier)
* configure : tester tous les pré-requis d'un coup ?
* ajouter une action pour lire les sons et les images dans les menus popup
* Nouveau widget de combat affichant les personnages par ordre d'initiative, autant de fois qu'ils ont d'action, avec leurs PV
* fenêtre indépendante permettant de lancer des dés, sans tenir compte du système de règle
* couleur d'arrière-plan pour les PictureItems
* ajouter des filtres de dissimulation sur une image, par exemple une liste de filtre activable
    * plus généralement, un système de calque pouvant être un masque, une annotation ou une autre image à superposer
* Suivi de campagne, par exemple :
    * nouveau type de fichier : .gmc qui serait une archive contenant les données (son, musique, image, etc.) et les .gma de chaque scénario
    * un nouveau menu déroulant (barre de fichier) qui propose d'afficher les anciens scénarios
    * un nouvel onglet "note" qui serait commun à tous les scénarios.
    * présence d'un format de stockage de l'ordre des scénarios
* aperçu pour les images (et les films) à la création des items
* MovieItem pour stocker des films
* traduire les messages d'erreurs (par exemple en passant pas des exceptions personnalisées possédant des attributs utilisés pour compléter des QString déjà traduites)
* mini gestionnaire de note (inspi evernote) permettant d'afficher (sous forme d'onglet, ou de fenêtre en plus) diverses information sous forme de texte
* PlaylistItem
* organigramme pour les scénarios complexes avec plusieurs choix possibles
* sauvegarder l'état de dépliement des arbres