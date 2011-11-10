## Required library on Linux
* SDL, SDL mixer, SDL sound
* Qt4 (qmake, qt linguist)
* libxml++
* and the standard C++ lib STL ;)

## Pour les conteneurs
### Liste
* bibliothèque standard C++ (STL) : list (ou vector, parce que c'est plus pratique pour accéder à n'importe quel élément pour le modifier)

### Arbre
* bibliothèque _Boost_ : property tree (en fait, il ne semble pas adapté à l'utilisation que l'on veut en faire. Par contre, pour le XML, ça a l'air pas mal)
* combinaison de conteneurs STL :
   * vecteurs imbriqués
   * map avec comme clé la position dans l'arbre (du genre "1.2.1")

## XML
* XML de Qt, mais dépend de Qt
* pour l'arbre, Boost gère le XML (avec RapidXML qui apparemment n'est pas complet mais ce n'est pas forcément grave pour nous)
* sinon libxml++, interface C++ de la bibliothèque libxml2 (C) de Gnome (mais utilisable indépendamment)
sous windows libxml++ s'installe via l'installer gtkmm qui amène toutes ses dépendance.

## Son
* SDL, couplé à SDL_mixer et SDL_sound