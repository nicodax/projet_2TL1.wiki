## unittest_user.py et unittest_test_user_instances

Seules les méthodes de vérification de mot de passe, de gestion des cours et de gestion des fichiers sont testées.

### TestPwdAdmin

Test pour la méthode self.verify_pwd. Nous vérifions qu'un appel de la méthode renvoie bien True en cas de mot de passe identique au mot de passe stocké à l'intérieur de l'objet et False dans tous les autres cas.

### TestCoursesStudent

Test pour les méthodes de gestion des cours :
* Nous vérifions que l'inscription à un cours est prise en compte si l'utilisateur n'y est pas déjà inscrit et rejetée dans tous les autres cas.
* Nous vérifions que la méthode self.is_in_course renvoie bien True si l'utilisateur est inscrit au cours et False dans tous les autres cas.
* Nous vérifions que la désinscription à un cours est prise en compte si l'utilisateur est déjà inscrit au cours et rejetée dans tous les autres cas.

Test pour les méthodes de gestion des fichiers :
* Nous vérifions que la création d'un fichier est prise en compte si ce fichier n'existe pas et rejetée dans tous les autres cas.
* Nous vérifions que la méthode self.is_in_files renvoie bien True si l'utilisateur possède le fichier et False dans tous les autres cas.
* Nous vérifions que la suppression d'un fichier est prise en compte si l'utilisateur possède ce fichier et rejetée dans tous les autres cas.