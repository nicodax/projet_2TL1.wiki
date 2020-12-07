<p align="center">[[images/architectureDiagram.png]]</p>

L'utilisateur a le choix d'effectuer des actions de deux façons :

* Via la CLI (Command Line Interface) ; l'utilisateur introduit des commandes depuis son terminal (UNIX, Mac) ou son command prompt (Windows). Celles-ci sont envoyées au programme et traitées sur base des interactions entre les classes définies dans les fichiers de classes (user.py, file.py et course.py).

* Via la GUI (Graphical User Interface) ; l'utilisateur interagit avec les différents boutons disponibles dans l'interface. Ceux-ci envoient au programme les différentes informations nécessaires au traitement de la demande de l'utilisateur. Le traitement de ces demandes au sein du programme s'effectue de la même façon qu'avec la CLI.

Le programme, lors du traitement, peut agir sur le ou les fichiers spécifiés par l'utilisateur par l'intermédiaire de la CLI ou de la GUI.

Le programme n'est toutefois pas capable d'interagir avec des fichiers qui lui sont inconnus. Avant d'agir sur un tel fichier, il est nécessaire que l'utilisateur le lui indique pour qu'il en enregistre les caractéristiques dans ses données de fonctionnement.

Si un affichage de contenu est nécessaire : 

* Via la GUI : le programme l'envoie à l'afficheur (Display) pour que l'utilisateur puisse le consulter et/ou le modifier.
* Via la CLI : le programme l'envoie soit à l'afficheur (Display), soit a la console (CLI).