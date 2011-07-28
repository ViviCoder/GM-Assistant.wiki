Liste de fonctionnalité général à tout objet:

   * fonction de sauvegarde:
      * input: fichier dans lequel placer la sauvegarde
      * action: "append" des données concernée par la sauvegarde dans le fichier.
   * fonction de chargement:
      * input: fichier dans lequel aller chercher la sauvegarde
      * action: restaurer l'objet tel qu'il était.
  
Listes des Objets:
1 objet par bloc du programme, de l'interface, qui hériteront tous d'un objet parent incluant les fonctionnalités ci dessus.

   * Plan du scénario:
      * liste en arbre des éléments importants du scénario, clivable, déroulant
   * Prise de note:
      * éditeur de texte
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
   * Historique de la table:
      * simple liste à puce
   * Musique d'ambiance:
      * lecteur de mp3: Bouton play/pause
      * liste de morceau disponible (par exemple dans le dossier sélectionné)
   * gestionnaire de Bruitage:
      * plusieurs bouton: appui appel la lecture du son du bouton.
   * barre d'outil:
      * fichier
         * sauvegarder une "partie" : appel à la méthode sauvegarde
         * charger une "partie"
         * Définition du fichier courant pour le player de musique
      * Bruitage: lien vers des site web donnant des listes de bruitage
      * about: petit clin d'oeil aux dev'
 

