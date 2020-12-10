## Présentation de l'arborescence du programme

Nous avons organisé le code en différents packages :

1. Le package classes comprend les scripts définissant toutes les classes présentées dans le diagramme de classes
    * Le fichier user.py définit les classes Admin et Student
    * Le fichier file.py définit la classe File
    * Le fichier course.py définit la classe Course
2. Le package cli comprend les scripts permettant la gestion des opérations de l'utilisateur dans l'interface en ligne de commande (définies dans le fichier __main__.py, situé au niveau du root du programme)
    * Le fichier cli_admin définit toutes les fonctions nécessaires a la gestion des commandes administrateur
    * Le fichier cli_student définit toutes les fonctions nécessaires a la gestion des commandes utilisateur (commandes de fonctionnement du programme)
    * Le fichier cli_common définit toutes les fonctions utilisées a fois pour la gestion des commandes administrateur et utilisateur
    * Le fichier cli_misc définit toutes les fonctions d'affichage console et de gestion des données persistantes du programme
3. Le package gui comprend les scripts permettant la gestion des opérations de l'utilisateur dans l'interface graphique :
    * Le fichier interface_graphique.py définit toutes les fonctions lancée depuis l'application pour la gestion de fichier et de fenetre.
    * Le fichier windows.py definit les classes indiquant la constructions des fenetres et du visuel de l'application.

## Présentation de l'organisation des tests unitaires :

Chacun des packages ci-dessus possède son propre set de tests unitaires. Ceux-ci sont situés dans un package appellé unit_testing et se trouvant au sein du package qu'il teste.

1. Pour le package classes :
    * Le fichier unittest_user.py définit tous les tests unitaires s'appliquant au fichier user.py
    * Le fichier unittest_file.py définit tous les tests unitaires s'appliquant au fichier file.py
    * Le fichier unittest_course.py définit tous les tests unitaires s'appliquant au fichier course.py
    * Les fichiers unittest_test_user_instances.py, unittest_test_file_instances.py et unittest_course_user_instances.py contiennent toutes les instances nécessaires aux tests de user.py, file.py et course.py
2. Pour le package cli :
    * Le fichier unittest_cli_admin.py définit tous les tests unitaires s'appliquant au fichier cli_admin.py
    * Le fichier unittest_cli_student.py définit tous les tests unitaires s'appliquant au fichier cli_student.py
    * Les fichiers cli_common.py et cli_misc ne sont pas testés car les fonctions sont soit simples, robustes,éprouvées et elle mêmes utilisées dans les tests unitaires pour les fichiers cli_admin.py et cli_student.py (toutes les fonctions liées à pickle), soit difficilement testables (les fonctions d'affichage console).
3. Pour le package gui :
    * Le fichier unittest_interface.py définit tous les tests unitaires s'appliquant au fichier interfaces_graphique.py
    * Le fichier unittest_windows.py définit tous les tests unitaires s'appliquant au fichier windows.py
