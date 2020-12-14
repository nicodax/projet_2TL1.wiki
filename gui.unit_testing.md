# Unittest_interface.py:
Ce fichiers test les fonctions comprises dans main.py. Il est séparé en trois classes représentant les
fenêtres de l'apllications et les fonctions sont réparties selon les fenêtre auquelles elles appartiennent.
Toutes les fonctions ne sont pas définie car la plupart sont déjà testées dans les unittest de cli ou de classes.

## TestLoginInterface:
Les 4 tests de cette classe représentant LoginWindow sont relié a son unique fonction, connexion.

### test_recognized_username:
On récupere la liste de tous les utilisateurs connus au travers de la fonction pickle_get puis on définit 
des variables contenants des noms utilisateurs. On vérifie ensuite que ces variables ce trouve dans la liste
récupérée au moyen d'un assertEqual.

### test_unknow_username:
On récupere la liste de tous les utilisateurs connus au travers de la fonction pickle_get puis on définit 
des variables contenants des noms utilisateurs. On vérifie ensuite que ces variables ne se trouve pas dans la liste
récupérée au moyen d'un assertEqual.

### test_good_password:
On récupère l'instence d'un etudiant grâce a pickle_get_instance et d'une variable contenant le nom de l'utilisateur.
Ensuite on définit un mot de passe. On vérifie ensuite si mot de passe correspond dans un assertEqual en faisant appel
à la fonction verify_pwd.

### test_wrong_password:
On récupère l'instence d'un etudiant grâce a pickle_get_instance et d'une variable contenant le nom de l'utilisateur.
Ensuite on définit un mot de passe. On vérifie ensuite si UnknownPasswordException est bien levée dans un assertRaises en faisant appel
à la fonction verify_pwd.



## TestToolInterface:
Seul un test est nécéssaire pour la classe représentant ToolWindow. Ce dernier est relié à la
fonction list_to_string qui est appelée par les fonctions list, sort_on_course et sort_on_tag.

### test_list_to_string:
test_list_to_string créer une variable contenant une liste de 'string' et une autre contenant une
chaine de caractère représentant la concaténations de chaque élément de la liste (séparé par une virgule).
On teste au moyen d'un assertEqual l'égalité entre cette chaine de caractère et la liste une fois traitée par la
fonction list_to_string.


## TestEditorInterface:
Seul un test est nécéssaire. Celui-ci est lié à la fonction delete. Les autres sont inutiles ou déjà
effectué dans les unittest de cli ou de classes.

### test_delete:
test_delete vérifie que le fichier a bien été supprimé. Pour ce faire, il fait appel a la fonction
new_file qui créer un fichier, puis il vérifie que ce dernier est bel et bien créé au travers un assertEqual.
Après il fait appel la fonction delete_file et vérifie, à nouveau au moyen d'un assertEqual, que la fonction a bien
été supprimé.