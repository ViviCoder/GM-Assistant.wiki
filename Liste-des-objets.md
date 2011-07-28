Liste de fonctionnalité général à tout objet:

   * fonction de sauvegarde:
      * input: fichier dans lequel placer la sauvegarde
      * action: "append" des données concernée par la sauvegarde dans le fichier.
   * fonction de chargement:
      * input: fichier dans lequel aller chercher la sauvegarde
      * action: restaurer l'objet tel qu'il était.
   * verrouillage ou 2 mode:: Edition/Jeu:
      * 2 états du programme:
         * Mode éditeur: possibilité de remplir tout les champs lors de la préparation de la partie
         * Mode jeu: la plupart des champs sont verrouillés (sauf prise de note p.ex.)

Listes des Objets:
1 objet par bloc du programme, de l'interface, qui hériteront tous d'un objet parent incluant les fonctionnalités ci dessus.

   * Plan du scénario:
      * liste en arbre des éléments importants du scénario, clivable, déroulant
      * méthode: mise en forme des données pour exportation sauvegarde
      * méthode: application des données en provenance d'une sauvegarde
   * Prise de note:
      * éditeur de texte
      * méthode: mise en forme des données pour exportation sauvegarde
      * méthode: application des données en provenance d'une sauvegarde
   * stats des PJ:
      * sous-objet "PJ": incluant ses stats, et des méthodes de jet de dés
         * attributs: les valeurs des stats
         * attribut: Jeu pratiqué
         * méthode: test de compétence, appel à l'objet jdr
            * input: score de la compétence
            * output: Réussite, Raté, marge (de réussite d'échec)
      * sous-objet "Système de règle": 1 par système de règle de jdr
         * méthode: test de compétence
            * input: nombre de dé, difficulté, méthode de comptage
            * output: Réussite, Raté, Marge
      * méthode: mise en forme des données pour exportation sauvegarde
      * méthode: application des données en provenance d'une sauvegarde
   * Historique de la table:
      * simple liste à puce
      * méthode: mise en forme des données pour exportation sauvegarde
      * méthode: application des données en provenance d'une sauvegarde
   * Musique d'ambiance:
      * lecteur de mp3: Bouton play/pause
      * liste de morceau disponible (par exemple dans le dossier sélectionné)
   * gestionnaire de Bruitage:
      * plusieurs bouton: appui appel la lecture du son du bouton.
      * méthode: mise en forme des données pour exportation sauvegarde
      * méthode: application des données en provenance d'une sauvegarde
   * barre d'outil:
      * fichier
         * sauvegarder une "partie" : appel à la méthode sauvegarde
         * charger une "partie"
         * Définition du fichier courant pour le player de musique
      * Bruitage: lien vers des site web donnant des listes de bruitage
      * about: petit clin d'oeil aux dev'
      * méthode: mise en forme des données pour exportation sauvegarde
      * méthode: application des données en provenance d'une sauvegarde

