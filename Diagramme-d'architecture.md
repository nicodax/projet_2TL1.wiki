<p align="center">[[images/architectureDiagram.png]]</p>

Au départ, l'utilisateur a deux possibilités : ouvrir l'interface graphique ou l'interface en ligne de commande.

### Interface graphique :

L'interface graphique (program sur le schéma) s'ouvre sur une page de login. Celle-ci lui demande de remplir ses identifiants utilisateur et vérifie qu'ils existent au sein du programme. Si c'est le cas, l'utilisateur est redirigé sur un explorateur de fichier. 

Celui-ci est en échange direct avec les fichiers de données stockés localement accessibles au programme. L'explorateur affiche une liste des fichiers disponibles et est capable de trier ces fichiers sur base de leurs étiquettes. L'utilisateur peut sélectionner un fichier et le renommer, le changer de place, le supprimer ou l'ouvrir pour travailler son contenu.

Si l'utilisateur désire modifier le contenu d'un fichier, il est redirigé sur un éditeur de fichier. Celui-ci connait la position du fichier dans le disque dur et est capable d'y écrire pour sauvegarder la modification de contenu quand l'utilisateur le lui demande.

### Interface console :

Pour utiliser l'interface console (CLI sur le schéma), l'utilisateur doit ouvrir le cmd prompt.

L'interface console est en contact direct avec les données de login et avec les fichiers de données à proprement parler.

Depuis cette interface, l'utilisateur est capable de lister l'entièreté des fichiers disponibles au programme, de les trier sur base de leurs étiquettes, de changer le nom d'un fichier, de le déplacer ou bien de l'ouvrir pour en modifier le contenu.

En cas d'ouverture du fichier, l'utilisateur est redirigé sur l'éditeur de fichier (cfr. Interface graphique ; l'éditeur de fichier est partagé par les deux interfaces).