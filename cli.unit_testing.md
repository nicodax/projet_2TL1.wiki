## unittest_cli_admin.py

Toutes les méthodes sont testées, à l'exception de list_all_admins car il s'agit d'une fonction d'affichage et non de manipulation de données

### TestNewStudent

Test de la fonction new_student. Nous vérifions qu'une nouvelle instance persistante de la classe Student est bien créée si le nom d'utilisateur spécifié n'existe pas déjà et si le mot de passe et sa confirmation entrés par l'utilisateur correspondent

### TestNewAdmin

Test de la fonction new_admin. Nous vérifions qu'une nouvelle instance persistante de la classe Admin est bien créée si le nom d'utilisateur spécifié n'existe pas déjà et si le mot de passe et sa confirmation entrés par l'utilisateur correspondent

### TestNewCourse

Test de la fonction new_course. Nous vérifions qu'une nouvelle instance persistante de la classe Course est bien créée si le code de cours spécifié n'existe pas déjà.

### TestDeleteStudent

Test de la fonction delete_student. Nous vérifions que l'instance persistante de la classe Student est bien supprimée si le username spécifié existe.

Si l'utilisateur a supprimer est inscrit a un ou plusieurs cours, nous vérifions que, avant sa suppression, il est désinscrit des cours adéquats.

### TestDeleteAdmin

Test de la fonction delete_admin. Nous vérifions qu'une instance persistante de la classe Adminest bien supprimée si le username spécifié existe.

### TestDeleteCourse

Test de la fonction delete_student. Nous vérifions que l'instance persistante de la classe Course est bien supprimée si le code du cours spécifié existe.

Si le cours a supprimer a un ou plusieurs étudiants inscrits, nous vérifions que, avant sa suppression, chacun des étudiants concernés est désinscrit du cours.

### TestCourseAddTeachers

Test de la fonction course_add_teacher. Nous vérifions que le titulaire spécifié est bien ajouté à la liste des titulaires de l'instance persistante du cours, si ce cours existe et si le titulaire n'est pas déjà titulaire de ce cours.

### TestCourseRemoveTeacher

Test de la fonction course_remove_teacher. Nous vérifions que le titulaire spécifié est bien retiré de la liste des titulaires de l'instance persistante du cours, si ce cours existe et si le professeur est déjà titulaire de ce cours.

Si l'argument all_teachers est marqué par True, la liste des titulaires du cours est réinitialisée (à vide).

### TestCourseAddDescription

Test de la fonction course_add_description. Nous vérifions que l'intitulé spécifié est bien ajouté à la description de l'instance persistante du cours, si ce cours existe.

### TestCourseRemoveDescription

Test de la fonction course_remove_description. Nous vérifions que la description de l'instance persistante du cours est bien réinitialisée (à vide), si ce cours existe.