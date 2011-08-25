### Modèles :
* ajout d'une méthode clear() qui vide le modèle (virtuelle pure)
* ajout de méthodes d'ajout d'élément à la fin (une pour `List`, plusieurs pour `Tree`)

### Itérateurs sur les modéles :
* simplification de l'héritage (avec moins de méthodes virtuelles)
* pour les itérateurs complexes (itUnchecked et itState), il faut des méthodes endUnchecked(), endState(State)
* pour `Tree::iterator`, ajout d'une méthode permettant de connaître la profondeur actuelle de l'itérateur dans l'arbre

### Références
* dans les appels de fonction, on utilise des références vers des objets plutôt que des objets eux-mêmes afin d'éviter la recopie. Si on veut qu'un objet ne puisse pas être modifié, il suffit de mettre le mot-clé `const` devant le type. Exemple : `const std::string &chaine`

### XML
* les méthodes de sauvegardes et de chargement de fichiers XML ne fonctionnent plus à base de chaînes de caractères, mais directement à partir de fichiers.