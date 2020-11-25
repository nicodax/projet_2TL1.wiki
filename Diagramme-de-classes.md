**Pour plus de précisions sur le fonctionnement des classes et méthodes du diagramme, se référer à la documentation du fichier classes.py**

<p align="center">[[images/umlDiagram.png]]</p>

Les classes Admins et Students héritent de la classe User.

Les classes Students et Courses sont en relation d'association bidirectionnelle : un cours peut comporter entre 0 et n étudiants et un étudiant peut être inscrit à entre 0 et n cours.

Les classes Students et Files sont en relation d'association bidirectionnelle : un étudiant peut posséder entre 0 et n fichiers.

Les classes Files et Courses sont en relation d'association bidirectionnelle : un cours peut être traité par entre 0 et n fichiers.

NB : le cas de "0" peut paraître particulier. Il tient compte du fait que, lors de sa création, une instance de classe n'est pas encore liée à d'autres instances.