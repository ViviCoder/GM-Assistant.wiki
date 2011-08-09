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

### type énuméré `Model::State`
* `sNone` : état de base
* `sProgress` : en cours
* `sSuccess` : réussi
* `sFailure` : échoué

### classe `Model::iterator` (descend de `std::iterator`)
* attributs :
   * `itType: IterationType`
   * `sState: State` (utilisé uniquement si `itType` vaut `itState`)
* méthodes :
   * _surcharge des méthodes et opérateurs d'un `std::iterator` dans les classes filles_
   * `type(): IterationType`
   * `state(): State`

### type énuméré `Model::IterationType`
* `itNormal` si itérateur normal
* `itUnchecked` si on parcourt uniquement les éléments non finis
* `itState` si un parcourt uniquement les éléments se trouvant dans un état donné