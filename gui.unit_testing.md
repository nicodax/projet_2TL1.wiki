# Unittest_interface.py:
Ce fichiers test les fonctions comprises dans main.py. Il est séparé en trois classes représentant les
fenêtres de l'apllications et les fonctions sont réparties selon les fenêtre auquelles elles appartiennent.
Toutes les fonctions ne sont pas définie car la plupart sont déjà testées dans les unittest de cli ou de classes.

## TestLoginInterface:
Les 4 tests de cette classe représentant LoginWindow sont relié a son unique fonction, connexion.

### test_recognized_username:

### test_unknow_username:

### test_good_password:

### test_wrong_password:




## TestToolInterface:
Seul un test est nécéssaire pour la classe représentant ToolWindow. Ce dernier est relié à la
fonction list_to_string qui est appelée par les fonctions list, sort_on_course et sort_on_tag.

### test_list_to_string:
test_list_to_string créer une variable contenant une liste de 'string' et une autre contenant une
chaine de caractère représentant la concaténations de chaque élément de la liste (séparé par une virgule).
On teste au moyen d'un assert l'égalité entre cette chaine de caractère et la liste une fois traitée par la
fonction list_to_string.


## TestEditorInterface::
Seul un test est nécéssaire. Celui-ci est lié à la fonction delete. Les autres sont inutiles ou déjà
effectué dans les unittest de cli ou de classes.

### test_delete:
test_delete vérifie que le fichier a bien été supprimé. Pour ce faire, il fait appel a la fonction
new_file qui créer un fichier, puis il vérifie que ce dernier est bel et bien créé au travers un assert.
Après il fait appel la fonction delete_file et vérifie, à nouveau au moyen d'un assert, que la fonction a bien
été supprimé.