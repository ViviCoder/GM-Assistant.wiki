### classe `Model` (virtuelle)
* types :
   * itérateur `iterator` (voir plus loin) (peut-être aussi `const_iterator`, mais très semblable)
   * type énuméré `State` (idem)
   * type énuméré `IterationType` (idem)
* constructeurs :
   * `Model()`
   * `Model(XMLcode: string)` (virtuelle)
* méthodes :
   * `toXML(): string` (virtuelle)
   * `fromXML(XMLcode: string)` (virtuelle)
   * `begin(): iterator` (virtuelle)
   * `beginUnchecked(): iterator` (virtuelle)
   * `beginState(state: State): iterator` (virtuelle)
   * `end(): iterator` (virtuelle)

### classe `Model::iterator` (hérite de `std::iterator`)
* attributs :
   * `itType: IterationType`
   * `sState: State` (utilisé uniquement si `itType` vaut `itState`)
* constructeurs :
   * `Model::iterator(type: IterationType, state: State)` (avec des valeurs par défaut : `itNormal` et `sNone`)
* méthodes :
   * _surcharge des méthodes et opérateurs d'un `std::iterator` dans les classes filles_
   * `type(): IterationType`
   * `state(): State`

### type énuméré `Model::State`
* `sNone` : état de base
* `sProgress` : en cours
* `sSuccess` : réussi
* `sFailure` : échoué

### type énuméré `Model::IterationType`
* `itNormal` si itérateur normal
* `itUnchecked` si on parcourt uniquement les éléments non finis
* `itState` si un parcourt uniquement les éléments se trouvant dans un état donné

### classe `List` (hérite de `Model`)
(est-ce qu'on garde ce nom-là vu que finalement un vecteur c'est peut-être mieux ? En même temps le mot vecteur c'est moche et pas parlant du tout)

* types :
   * itérateur `iterator` (voir plus loin)
* attributs :
   * `data: std::vector<pair<std::string,State>>`
* constructeurs et méthodes :
   * _implémente les constructeurs et méthodes virtuelles de `Model`_
   * operateur `[int]: pair<std::string,State>`
   * `setContent(index: int, content: std::string)`
   * `setState(index: int, content: std::string)`
   * `insert(index: int, item: pair<std::string,State>)`

### classe `List::iterator` (hérite de `Model::iterator`)
* _surcharge des méthodes nécessaires de std::iterator pour gérer les différents itérateurs_