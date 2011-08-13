### classe `Model` (virtuelle)
* types :
   * itérateur `iterator` (voir plus loin) (peut-être aussi `const_iterator`, mais très semblable)
   * type énuméré `State` (_idem_) _pas forcément membre de la classe, à voir_
   * type énuméré `IterationType` (_idem_)
* constructeur :
   * `Model(XMLCode: std::string)`
* méthodes :
   * `toXML(): std::string` (virtuelle, constante)
   * `fromXML(XMLcode: std::string)` (virtuelle)
   * `begin(): iterator` (virtuelle, constante)
   * `beginUnchecked(): iterator` (virtuelle, constante)
   * `beginState(state: State): iterator` (virtuelle, constante)
   * `end(): iterator` (virtuelle, constante)
   * `clear()` (virtuelle)

### classe `Model::iterator` (hérite de `std::iterator`)
* attributs :
   * `itType: IterationType`
   * `sState: State` (utilisé uniquement si `itType` vaut `itState`)
* constructeurs :
   * `Model::iterator(type: IterationType, state: State)` (avec des valeurs par défaut : `itNormal` et `sNone`)
* méthodes :
   * _surcharge des méthodes et opérateurs d'un `std::iterator` dans les classes filles_
   * `type(): IterationType` (constante)
   * `state(): State` (constante)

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
   * opérateur `[index: int]: pair<std::string,State>`
   * `setContent(index: int, content: std::string)` }
   * `setState(index: int, state: State)` } _uniquement si l'opérateur ne fonctionne pas en écriture_
   * `insert(index: int, content: std::string, state: State)`
   * `remove(index: int)`
   * `move(currentIndex: int, futureIndex: int)`

### classe `List::iterator` (hérite de `Model::iterator`)
* _surcharge des méthodes nécessaires de `std::iterator` pour gérer les différents itérateurs_

### classe `Tree` (hérite de `Model`) _en supposant qu'on a choisi l'implémentation en vecteurs imbriqués_
* types :
   * itérateur `iterator` (voir plus loin)
* attributs :
   * `sContent: std::string`
   * `sState: State`
   * `vChildren: std::vector<Tree>*`
* constructeurs et méthodes :
   * _implémente les constructeurs et méthodes virtuelles de `Model`_
   * opérateur `[indices: std::string]: pair<std::string,State>`
   * `setContent(indices: std::string, content: std::string)` }
   * `setState(indices: std::string, state: State)` } idem _que pour `List`_
   * `insert(indices: std::string, item: pair<std::string,State>)`
   * `remove(indices: std::string)`
   * `move(currentIndices: std::string, futureIndices: std::string)`
* ne pas oublier le destructeur

### classe `Tree::iterator` (hérite de `Model::iterator`)
* _surcharge des méthodes nécessaires de `std::iterator` pour gérer les différents itérateurs_

### classe `Engine`
* attributs
   * `tScenario: Tree`
   * `sNotes: std::string`
   * `vCharacters: std::vector<Character>`
   * `lHistory: List`
   * `lMusic: List`
   * `lEffects: List`
   * `iMusic: List::iterator`
   * `iEffects: List::iterator`
* constructeurs
   * `Engine()`
   * `Engine(file: std::string)`
* méthodes
   * `fromFile(file: std::string)`
   * `toFile(file: std::string)` (constante)
   * `scenario(): Tree` (constante)
   * `notes()`, _etc._
   * `character(index: int): Character` (constante)
   * `addCharacter(new: Character)` (constante)
   * `removeCharacter(index: int)`
   * `currentMusic(): List::iterator` (constante)
   * `currentEffect(): List::iterator` (constante)
   * `resetMusic(): List::iterator` _remet l'itérateur au niveau du premier morceau en cours, à la fin s'il n'y en a pas_
   * `resetEffects(): List::iterator` idem _pour les bruitages_

### classe `Character`
* attributs :
   * `sName: std::string`
   * `sPlayer: std::string`
   * `vCharacteristics: std::vector<Characteristic>`
* constructeurs :
   * `Character(name: std::string, player: std::string)`
* méthodes :
   * ̀`name(): std::string` (constante)
   * `player(): std::string` (constante)
   * `characteristic(index: int): Characteristic` (constante)
   * `addCharacteristic(new: Characteristic)`
   * `removeCharacteristic(index: int)`

### classe `Characteristic`
* attributs :
   * `sName: std::string`
   * ̀`fValue: float` (c'est sûr que `int` est plus fréquent, mais bon... à voir)
* constructeurs :
   * `Characteristic(name: std::string, value: float)`
* méthodes :
   * `name(): std::string` (constante)
   * `value(): float` (constante)
   * `setValue(value: float)`
   * `test(rules: RulesSystem): int` (nombre de réussites) **Encore un peu flou. À préciser**