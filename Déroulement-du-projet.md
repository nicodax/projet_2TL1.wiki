## Classes UML :

* Le squelette des classes UML a d'abord été défini le 15/11 (commit 772511544ba6930bbc6da3b96da4bbfa3df3d5cb)
* Ce squelette a ensuite été étoffé et documenté jusqu'au 20/11 (commits b1128aff9e1b259d677bb9fb4d15e98feeb1e525 et e1de4e735cdce2ba6dc500a642dfe5a3ed6c2bb7)
* Initialement, les interactions entre les classes avaient été codées directement au sein même des classes. Afin de permettre une division du fichier classes.py (devenu bien trop long pour une lecture aisée), nous avons décidé de diviser ce fichiers en trois fichiers différents : user.py, file.py et course.py. Pour ce faire, il a été nécessaire de changer le moyen d'interactions entre les différentes classes. Ces interactions sont depuis gérées un étage plus haut, au niveau du package cli. Ces différents changements forment une portion de la grosse restructuration du 2/12 (commit 9c12c2536e49240af903daf58408cf30bc7854c4)
* Depuis lors, le package classes reste grosso modo inchangé. Seules quelques méthodes on été ajoutées afin de permettre quelques opérations qui n'avaient pas été envisagées lors de la conception.
* Les tests unitaires du package classes ont été écrits le 4/12 (commit 2540ec54a3b508f75fcaeef3cae693c2db051866)

## CLI :

* Initialement, nous avions commencés à travailler sur l'interface en ligne de commandes avec le module argparse. Chaque commande demandait donc un fichier dédié (22/11 commits 1896a4de0dbbca4fae059602ec36553cce6941b6 et 0cf2ce5928edfe3905d38fb274d62c3a011c5be8)
* Suite aux recommandations de Mme. Van Den Schrieck, nous nous sommes renseignés sur le module cmd et avons commencé à l'implémenter dans notre code le 26/11 (commit b58035beb6d055214572a3047e03c4a51659c9ec)
* Nous avons progressivement complété les différentes méthodes et fonctions nécessaires à l'utilisation du programme par un utilisateur
* Le 3/12, nous avons initialisé une interface de commande alternative réservée aux utilisateurs administrateurs (commit b58035beb6d055214572a3047e03c4a51659c9ec)
* Nous avons continués a créer, modifier et refactorer ces différentes méthodes et les fonctions sous-jacentes jusqu'au 6/12 (commit 3f68b6864f64941d66c7e0f37d4103e029fe335f)
* Nous avons documentés les fonctions du module le 8/12 (commits c5ec8a180e3bd2c30fed9ff5886c0340779d395f et 9e0c368c8b7b1dd998937c01a1b1ad4b89d5ac93)
* Nous avons écrit les tests unitaires pour le package cli entre le 9/12 et le 10/12 (commits dc6c9eca44c2cadf7c3106805e4a461f5379be19 et 2c46ef4bb78a5e660eea88dc8baef5813924cb35)

## GUI :

* Initialement, nous avions commencé à définir les fenêtres de l'interface graphique à l'aide de gtk - 15/11 (commit 441751708c7af5b11ef959bf2145f77aaad8069a)
* Suite aux conseils de Mme Van Den Schrieck, nous avons changés de module pour adopter kivy à la place - 6/12 (commit b9f7c61922a39da5752314d8f541f034afb68880)
* Nous avons ensuite définis les fonctions, méthodes et classes, ainsi que leur documentation (PRE/POST/RAISES), que nous avons jugés nécessaires au fonctionnement de l'interface graphique - 8/12 (commit e5c69b8feb59b71b60d300f682dd651c4e5d882f)
* Nous avons écrits les tests unitaires (programmation par contrat car le code n'existait pas encore à ce moment là) pour le module gui le 10/12 (commit 4d743910063135e96ae6e8005bbad7e471a01d6f)
* Nous avons continué a étoffer les méthodes et fonctions nécessaires au fonctionnement de l'interface graphique utilisateur jusqu'au 14/12 (dernier commit ec88c828bc35b23cc58e54a37c6c49cd594a4b38)
* Nous avons commencé a, laborieusement, optimiser l'ergonomie de notre interface graphique avec des listes déroulantes le 15/12 (commit 90d598881ccb6b0125782ad693f150c0eb8f609c)
* Nous avons continué à optimiser l'ergonomie, pour finalement abandonner les listes déroulantes jusqu'au 16/12
* Nous avons finalisés l'implémentation des docstrings pour toutes les fonctions du module gui le 16/12 (commit f7b6e54a9a3afc99d1836eeaf866a5028bc4c041)
* Nous avons paufiné le rendu final de l'interface graphique et du programme le 16/12 (commit à venir [A COMPLETER UNE FOIS FAIT])