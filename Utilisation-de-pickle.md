Dans le projet, nous utilison le module pickle afin d'assurer une forme de persistance dans nos données.

Quatre classes forment la structure interactive du programme : Student, Admin, File et Course. Chacune d'entre elles est associée à un fichier binaire de sauvegarde créé par pickle (.pkl dans les conventions de notre projet).

Chacun de ces fichiers binaires correspond a un dictionnaire en python. Ces dictionnaires, appellés respectivement all_students, all_admins, all_files et all_courses par convention, possèdent tous la même structure :

* un premier élément de clé "name_id_dict" correspondant lui même à un dictionnaire de type {object_unique_name : object_unique_id}
* un deuxième élément de clé "objects_dict" correspondant à un dictionnaire de type {object_unique_id : object_instance}

En plus de ces quatres fichiers, un cinquième sert a stocker les valeurs des compteurs d'identifiants uniques pour chaque classe. Ce dernier, appellé id_dict par convention, contient trois élément de clé respectivement "user", "file" et "course".

* La valeur associée à la clé "user" correspond à la valeur du compteur d'identifiants uniques pour les utilisateurs (ce compteur est partage pour les classes Student et Admin)
* La valeur associée à la clé "file" correspond à la valeur du compteur d'identifiants uniques pour les fichiers
* La valeur associée à la clé "course" correspond à la valeur du compteur d'identifiants uniques pour les cours

Chaque nouvelle instance d'une des quatre classes du programme va utiliser ce compteur pour attribuer une valeur à son identifiant unique. Le programme va ensuite l'incrémenter et en sauvegarder la modification dans le fichier binaire id_dict.pkl afin qu'elle soit prête à être utilisée pour initialiser la prochaine instance de la classe.

Prenons l'utilisateur administrateur root comme exemple. Cet utilisateur est codé au sein du programme et sera toujours le premier utilisateur défini : il aura donc toujours l'id 0.

Juste avant sa création, all_admins et id_dict ont respectivement cette forme :
* all_admins = {"name_id_dict" : {}, "objects_dict" : {}}
* id_dict = {"user" : 0, "file" : 0, "course" : 0}

Lors de sa création, le constructeur de la classe Admin va récupérer la valeur contenue à la position id_dict["user"] et l'attribuer à self.__user_id.

Juste après sa création, le programme va incrémenter la valeur contenue à la position id_dict["user"] et les dictionnaires all_admins et id_dict auront respectivement la valeur :
* all_admins = {"name_id_dict" : {"root" : 0}, "objects_dict" : {0 : \<Admin class object>}}
* id_dict = {"user" : 1, "file" : 0, "course" : 0}

## cli.cli_misc.py

Le fichier cli_misc.py contient, entre autres, les fonctions permettant de manipuler les fichiers .pkl.

### pickle_save(all_students=None, all_admins=None, all_files=None, all_courses=None, id_dict=None)

Cette fonction permet d'enregistrer les modifications apportées sur un, plusieurs ou tous les dictionnaires stockés par pickle.

Reprenons l'exemple de l'utilisateur administrateur root. Pour sauvegarder all_admins après avoir créé root, l'appel suivant est nécessaire :
<p align="center">cli.cli_misc.pickle_save(all_admins=all_admins)</p>

### pickle_get(students_arg=False, admins_arg=False, files_arg=False, courses_arg=False, id_dict_arg=False)

Cette fonction permet de récupérer un, plusieurs ou tous les dictionnaires stockés par pickle.
La fonction retourne une liste de cinq éléments :
* L'élément d'index 0 correspondra toujours à all_students si l'argument student_arg==True
* L'élement d'index 1 correspondra toujours à all_admins si l'argument admins_arg==True
* L'élement d'index 2 correspondra toujours à all_files si l'argument all_files==True
* L'élement d'index 3 correspondra toujours à all_courses si l'argument all_courses==True
* L'élement d'index 4 correspondra toujours à id_dict si l'argument id_dict==True

Reprenons l'exemple de l'utilisateur administrateur root. Pour accéder à all_admins (et donc à root), l'appel suivant est nécessaire :
<p align="center">all_students = cli.cli_misc.pickle_get(admins_arg=True)[1]</p>

### pickle_get_instance(name, student=False, admin=False, file=False, course=False)

Cette fonction permet de récupérer une instance (spécifiée par son nom unique) d'une classe (spécifiée par un argument à True). La fonction ne permet de récupérer qu'une seule instance à la fois, aussi mettre plus d'un des arguments optionnels à True génère une erreur.

Reprenons l'exemple de l'utilisateur administrateur root. Pour accéder à root, l'appel suivant est nécessaire :
<p align="center">root_instance = cli.cli_misc.pickle_get_instance("root", admin=True)</p>

### pickle_get_file_if_owned(user_instance, pathname)

Cette fonction permet de récupérer une instance (spécifiée par son nom pathname unique) d'un fichier si et seulement si l'objet utilisateur (spécifié par user_instance) le possède.

Prenons pour exemple un fichier files/hello_world.txt. Pour accéder à son instance au sein du programme, la commande suivante est nécessaire :
<p align="center">hello_world_instance = cli.cli_misc.pickle_get_file_if_owned("files/hello_world.txt", <Student class object>)</p>

Notons que cette fonction peut être utilisée pour rapidement déterminer si un fichier existe au sein du programme ou appartient à un utilisateur spécifique. Chacun de ces deux cas génère une exception spécifique qui peut être interprétée et utilisée au sein du programme.
