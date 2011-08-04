### Objet "Macro"
* contient :
   * Arbre (scénario)
   * Listes (historique, morceaux, bruitages)
   * Texte (prise de notes)
   * PJs
* permet de :
   * sauvegarder
   * charger

### Objet "Modèle" (abstrait ?)
* contient :
* permet de :
   * cocher des items (pour savoir où on en est)
   * se convertir en XML
   * se construire à partir de XML
   * indiquer le premier élément non coché (que l'on peut mettre en valeur sur l'interface (couleur ou carrément ligne de texte "à suivre :")), _etc_.

### Objet "Liste" (hérite de "Modèle")
* contient :
   * une liste (ou vecteur) d'éléments
   * une liste ------------ indiquant l'état (par ex. coché ou non) de l'élément correspondant
* permet de :

### Objet "Arbre" (hérite de "Modèle")
* contient :
   * un arbre avec des éléments (et un autre avec l'état ?)
* permet de :

et ceux de l'autre page...