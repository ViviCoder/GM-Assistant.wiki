Le fichier de sauvegarde est en cours de modification.

## Etat actuel
c'est un fichier .xml contenant les données du jeu, et des liens symboliques vers les fichier "son" et "image".
L'extension est .gma mais c'est bien un .xml

## Objectif
Que le fichier de sauvegarde soit autonome et complet.
Il est donc à l'étude d'utiliser un .zip (renommé en .gma/.gmc) qui contiendra le fichier .gma actuel (qui redeviendra un .xml) et des dossiers qui contiendront les différents fichiers nécessaire à la partie ("son", "image", etc.)

Le format zip présente l'avantage de pouvoir réunir plusieurs fichier en un seul, d'être très largement utilisé (OpenOffice les utilises dans le même but, cf .odt), et si besoin est, de pouvoir compresser les données.

## Bibliothèques candidate
* la [LibZip](http://www.nih.at/libzip/) semble proposer ce dont on a besoin, elle n'est qu'en C mais est disponible dans tout les dépôts (linux et Mac).
* la [LibArchive](http://code.google.com/p/libarchive/)
* [QuaZip](http://quazip.sourceforge.net/index.html) un super truc qui fait une couche d'abstraction pour manipuler des fichiers zip comme des objets Qt, mais pas de paquet...

## Structure du fichier
### fichier scénario : .gma
* fichier donnée .xml (déjà existant
* dossier "sounds" : contenant les musiques et bruitages
* dossier "images" : contenant les images

### fichier campagne : .gmc
* fichier .xml : contenant les infos sur la campagne, les liens vers les .xml de scénarii affiliés, etc.
* dossier "scenario" : contenant les .xml des scénarii affiliés
* dossier "sounds" : contenant les musiques et bruitages
* dossier "images" : contenant les images

Les deux classes correspondant à ces fichiers ont un certain nombre de points communs. Il serait bon de les faire dériver d'une classe mère qui implémente des méthodes communes.