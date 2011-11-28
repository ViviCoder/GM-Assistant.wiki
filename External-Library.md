## Required library
* SDL, SDL mixer, SDL sound
* Qt4 (qmake, qt linguist)
* libxml++
* and the standard C++ lib STL ;)

## Pour les conteneurs
### List
* standard lib C++ (STL) : list (or vector, beacause it is easier to access each element to change it)

### Tree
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