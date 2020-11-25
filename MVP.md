### Ecrire des notes

Le programme doit intégrer un éditeur de texte permettant de faire deux choses :

* Ecrire un fichier texte comportant des options de format de texte et de mise en forme.
* Ecrire un script python.

Le programme doit donner la possibilité, lors de la création du fichier, de déterminer l’extension du fichier (.txt ou .py).

### Enregistrer des notes

Le programme doit permettre d’enregistrer les fichiers crées dans une base de données.

Celle-ci sera accessible en local uniquement mais nous laissons la possibilité d’implémenter un service web afin de communiquer avec la BDD en utilisant internet comme support.

### Télécharger des notes

Le programme doit permettre de récupérer un fichier enregistré sur la BDD et de l’enregistrer en local afin de pouvoir l’utiliser en dehors du programme.

### Modifier des notes

Le programme doit permettre de récupérer un fichier enregistré sur la BDD, de le stocker en local provisoirement dans un dossier temporaire, de l’envoyer à l’éditeur de texte du programme et enfin de le renvoyer à la BDD pour le sauvegarder.

Le dossier temporaire est vidé à chaque fois que l’utilisateur effectue un « push » et que celui-ci est accepté par la BDD.