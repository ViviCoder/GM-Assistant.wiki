### classe `Model` (virtuelle)
* types :
   * itérateur `iterator` (voir plus loin)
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

### classe `Model::iterator` (descend de `std::iterator`)
* attributs :
   * `type: iterationType` (`itNormal` si itérateur normal, `itUnchecked` si seulement non finis, `itState` si un seul état)
   * `state: State` (utilisé uniquement si `itType` vaut `itState`)
* méthodes :
   * _surcharge des méthodes et opérateurs d'un `std::iterator` dans les classes filles_
