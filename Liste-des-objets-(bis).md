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

### Objet "Liste" (hérite de "Modèle")
* contient :
   * une liste (ou vecteur) d'éléments
   * une liste ------------ indiquant l'état (par ex. coché ou non) de l'élément correspondant
* permet de :
