### Objet "Macro"
* contient :
   * Arbre (scénario)
   * Listes (historique, morceaux, bruitages)
   * Texte (prise de notes)
   * PJs
* permet de :
   * sauvegarder
   * charger

### Objet "Modèle" (abstrait)
* contient : des éléments (dépend des classes filles)
* permet de :
   * d'affecter un état à un élément (rien, en cours, réussi, échoué, _etc_.)
   * se convertir en XML
   * se construire à partir de XML
   * indiquer le premier élément non terminé (que l'on peut mettre en valeur sur l'interface (couleur ou carrément ligne de texte "à suivre :")) ou même la liste (ou un itérateur, qu'il faudra créer) des éléments non terminés ou dans un état précis (**pourra être utilisé pour changer ce qui est affiché dans la vue** : onglets ou boutons pour passer d'une vue à l'autre) 

### Objet "Liste" (hérite de "Modèle")
* contient :
   * une liste (ou vecteur) d'éléments
* permet de :

### Objet "Arbre" (hérite de "Modèle")
* contient :
   * un arbre (voir comment on le gère) avec des éléments
* permet de :

### Objets itérateurs correspondant

et ceux de l'ancienne autre page...

### objet "PJ":
   * informations sur le perso :
      * nom
      * stats (voir objet "Carac")
   * test de compétences selon un système de règle de JdR (voir objet "Système de règles")

### objet "Carac" :
   * valeur (pouvant être modifiée)
   * système de règles pour les tests

### objet "Système de règles" :
   * jeu et règles associées, à savoir, pour chaque type de lancer :
      * nombre de dés
      * difficulté
      * méthode de comptage
      * etc
