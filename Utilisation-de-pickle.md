Dans le projet, nous utilison le module pickle afin d'assurer une forme de persistance dans nos données.

Quatre classes forment la structure interactive du programme : Student, Admin, File et Course. Chacune d'entre elle est associée à un fichier binaire de sauvegarde créé par pickle.

Chacun de ces fichiers binaires correspond a un dictionnaire en python. Ces dictionnaires, appellés respectivement all_students, all_admins, all_files et all_courses respectivement, possèdent tous la même structure :

