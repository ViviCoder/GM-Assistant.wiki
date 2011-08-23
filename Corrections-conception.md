### Modèles :
* ajout d'une méthode clear() qui vide le modèle (virtuelle pure)

### Itérateurs sur les modéles :
* simplification de l'héritage (avec moins de méthodes virtuelles)
* pour les itérateurs complexes (itUnchecked et itState), il faut des méthodes endUnchecked(), endState(State)
* pour `Tree::iterator`, ajout d'une méthode permettant de connaître la profondeur actuelle de l'itérateur dans l'arbre