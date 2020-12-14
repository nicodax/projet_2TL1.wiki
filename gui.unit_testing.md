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


## TestEditorInterface::

### test_delete: