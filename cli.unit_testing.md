## unittest_cli_admin.py

Toutes les fonctions sont testées, à l'exception de list_all_admins car il s'agit d'une fonction d'affichage et non de manipulation de données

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

## unittest_cli_student.py

Toutes les fonctions sont testées, à l'exception des fonctions de listing (list_subbed_courses, list_owned_files, list_sorted_files_on_tags, list_sorted_files_on_course), pour la même raison que celle évoquée en haut de ce document, et de la fonction open_file_in_vi car celle-ci ne fait que deux lignes et qu'il est facile de vérifier et de prouver qu'elle fonctionne en l'exécutant.

### TestNewFile

Test de la fonction new_file. Nous vérifions qu'une nouvelle instance persistante de la classe File est bien créée avec le pathname spécifié (le fait que le fichier n'existe pas déjà est testé un niveau plus haut, dans __main__.py). 

La fonction accepte différent types d'arguments et nous testons de façon extensive que chaque combinaison donne le résultat attendu.

Nous vérifions que l'utilisateur créateur possède le fichier. Si un course_id est précisé dans les arguments, nous vérifions que le cours adéquat a intégré l'association avec le nouveau fichier.

### TestDeletefile

Test de la fonction delete_file. Nous vérifions que l'instance persistante de la classe File identifiée par le pathname spécifié (le fait que le fichier existe est testé un niveau plus haut, dans __main__.py) est bien supprimée.

Nous vérifions que l'instance persistante de l'utilisateur propriétaire est mise à jour pour tenir compte de la suppression du fichier. Si un course_id est précisé dans l'instance du fichier a supprimer, nous vérifions que le cours adéquat a intégré la fin d'association avec le fichier.

### TestFileChangeScriptAttribute

Test de la fonction file_change_script_attribute. Nous vérifions que la nouvelle valeur de script est bien mise a jour dans l'instance persistante du fichier.

### TestFileAddCourse

Test de la fonction file_add_course. Si le cours spécifié existe, nous vérifions que l'association entre le fichier et le cours spécifié est bien prise en compte, autant du côté fichier que du côté cours.

Le fait que le fichier existe et appartient à l'utilisateur est testé un niveau plus haut, dans __main__.py.

### TestFileAddTag

Test de la fonction file_add_tag. Si l'étiquette n'est pas déjà spécifié, nous vérifions que l'instance persistante du fichier tient compte de l'ajout d'une étiquette.

Le fait que le fichier existe et appartient à l'utilisateur est testé un niveau plus haut, dans __main__.py.

### TestFileRemoveCourse

Test de la fonction file_remove_course. Nous vérifions que l'attribut course_id de l'instance persistante du fichier spécifié est réinitialisée (à vide).

Le fait que le fichier existe et appartient à l'utilisateur est testé un niveau plus haut, dans __main__.py.

### TestFileRemoveTag

Test de la fonction file_remove_tag. Si le tag spécifié est référencé dans la liste des étiquettes du fichier, nous vérifions que l'étiquette est retirée de l'instance persistante du fichier.

Le fait que le fichier existe et appartient à l'utilisateur est testé un niveau plus haut, dans __main__.py.

### TestMoveFile

Test de la fonction move_tag. Nous vérifions que l'attribut pathname de l'instance persistante du fichier est bien modifié.

Le fait que le fichier existe et appartient à l'utilisateur est testé un niveau plus haut, dans __main__.py.

### TestSubscribeUserToCourse

Test de la fonction subscribe_user_to_course. Si le cours existe, nous vérifions que l'utilisateur est correctement inscrit au cours.

### TestUnsubscribeUserFromCourse

Test de la fonction unsubscribe_user_from_course. Si le cours existe, nous vérifions que l'utilisateur est correctement désinscrit du cours.