[[images/architectureDiagram.png]]

Au départ, l'utilisateur a deux possibilités : ouvrir l'interface graphique ou l'interface en ligne de commande.

### Interface graphique :

L'interface graphique (program sur le schéma) s'ouvre sur une page de login. Celle-ci lui demande de remplir ses identifiants utilisateur et vérifie qu'ils existent au sein du programme. Si c'est le cas, l'utilisateur est redirigé sur un explorateur de fichier. 

Celui-ci est en échange direct avec les fichiers de données stockés localement accessibles au programme. L'utilisateur peut sélectionner un fichier et le renommer, le changer de place, le supprimer ou l'ouvrir pour travailler son contenu.

Si l'utilisateur désire modifier le contenu d'un fichier, il est redirigé sur un éditeur de fichier. Celui-ci connait la position du fichier dans le disque dur et est capable d'y écrire pour sauvegarder la modification de contenu quand l'utilisateur le lui demande.

L'éditeur affiche en temps réel le contenu du fichier temporaire sur le moniteur