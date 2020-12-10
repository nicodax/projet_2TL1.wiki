## unittest_user.py et unittest_test_user_instances.py

Seules les méthodes de vérification de mot de passe, de gestion des cours et de gestion des fichiers sont testées.

### TestPwdAdmin

Test pour la méthode self.verify_pwd. Nous vérifions qu'un appel de la méthode renvoie bien True en cas de mot de passe identique au mot de passe stocké à l'intérieur de l'objet et False dans tous les autres cas.

### TestCoursesStudent

Test pour les méthodes de gestion des cours auxquels l'utlisateur est inscrit :
* Nous vérifions que l'inscription à un cours est prise en compte si l'utilisateur n'y est pas déjà inscrit et rejetée dans tous les autres cas.
* Nous vérifions que la méthode self.is_in_course renvoie bien True si l'utilisateur est inscrit au cours et False dans tous les autres cas.
* Nous vérifions que la désinscription à un cours est prise en compte si l'utilisateur est déjà inscrit au cours et rejetée dans tous les autres cas.

Test pour les méthodes de gestion des fichiers appartenant a l'utilisateur :
* Nous vérifions que la création d'un fichier est prise en compte si ce fichier n'existe pas et rejetée dans tous les autres cas.
* Nous vérifions que la méthode self.is_in_files renvoie bien True si l'utilisateur possède le fichier et False dans tous les autres cas.
* Nous vérifions que la suppression d'un fichier est prise en compte si l'utilisateur possède ce fichier et rejetée dans tous les autres cas.

## unittest_file.py et unittest_test_file_instances.py

Seules les méthodes de gestion des étiquettes sont testées.

### TestTagsFile

Test pour les méthodes de gestion des étiquettes du fichier :
* Nous vérifions que la création d'une étiquette est prise en compte si cette étiquette n'existe pas et rejetée dans tous les autres cas.
* Nous vérifions que la méthode self.is_in_tags renvoie bien True si le fichier possède l'étiquette et False dans tous les autres cas.
* Nous vérifions que la suppression d'une étiquette est prise en compte si le fichier possède cette étiquette et rejetée dans tous les autres cas.

## unittest_course.py et unittest_test_course_instances.py

Seules les méthodes de gestion des professeurs, de gestion des fichiers associés et de gestion des étudiants inscrits sont testées.

### TestTeachersCourse

Test pour les méthodes de gestion des professeurs titulaires du cours :
* Nous vérifions que l'inscription d'un titulaire est prise en compte si ce professeur n'est pas deja titulaire et rejetée dans tous les autres cas.
* Nous vérifions que la méthode self.is_in_teachers renvoie bien True si le professeur est titulaire du cours et False dans tous les autres cas.
* Nous vérifions que la désinscription d'un titulaire est prise en compte si le professeu est déjà titulaire et rejetée dans tous les autres cas.

### TestFilesCourse

Test pour les méthodes de gestion des fichiers associés au cours :
* Nous vérifions que la création d'un fichier (ou la modification de son attribut self.__course_id) est prise en compte si ce fichier n'est pas déjà associé au cours et rejetée dans tous les autres cas.
* Nous vérifions que la méthode self.is_in_files renvoie bien True si le cours connait ce fichier et False dans tous les autres cas.
* Nous vérifions que la suppression d'un fichier (ou la modification de son attribut self.__course_id) est prise en compte si ce fichier est déjà associé au cours et rejetée dans tous les autres cas.

### TestStudentsCourse

Test pour les méthodes de gestion des étudiants inscrits au cours :
* Nous vérifions que l'inscription d'un étudiant est prise en compte si cet étudiant n'est pas déjà inscrit au cours et rejetée dans tous les autres cas.
* Nous vérifions que la méthode self.is_in_students renvoie bien True si l'étudiant est inscrit au cours et False dans tous les autres cas.
* Nous vérifions que la désinscription d'un étudiant est prise en compte si cet étudiant est déjà inscrit au cours et rejetée dans tous les autres cas.