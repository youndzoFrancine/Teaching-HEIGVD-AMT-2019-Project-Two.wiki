# API GestionCours

### Objectifs 

GestionCours est une application RESTful qui permet la gestion des cours. Un cours peut avoir un ou plusieurs laboratoires. Un cours(Subject) est définit par son ID, son nom et son nombre de crédits etcs. Un utilisateur peut s'incrire à zero ou plusieurs cours d'ou la table Enrollments qui a pour clé primaire l'ID du cours suivi et l'adresse email de l'utilisteur qui s'inscrit à un cours. 
 
### Détails techniques
 
la base de données(gestioncours) tourne dans un conteneur accessible via 192.168.99.100:3308 et contient les tables citées plus haut : `subject_entity`,`enrollment_entity` et `labos`. 
les premières insertions se font via le fichier `data.sql`. Il est exécuté au lancement de l'application. Ainsi une fois le login fait et le token acquis on peut directement tester la pagination. 

 
### fonctionnalités 

L'application expose trois endpoints et pour pouvoir exécuter toutes les méthodes il faut fournir un token valide.

 - `labos-api-controller`

Seul un utilisateur avec le rôle admin peut créer, supprimer et mettre à jour un laboratoire. Vu que dans le laboratoire on ne renseigne pas le contenu, l'update du laboratoire ne fait pas trop sens. les laboratoires sont liés à un cours. la suppression d'un sujet n'entraine pas la suppression du cours.

- `subjects-api-controller`

Seul un utilisateur avec le rôle admin peut créer, supprimer et mettre à jour un laboratoire. Vu que dans le laboratoire on ne renseigne pas le contenu, l'update du laboratoire ne fait pas trop sens. les laboratoires sont liés à un cours. la suppression d'un sujet n'entraine pas la suppression du cours.


- `enrollments-api-controller`

Tous les utilisateurs peuvent s'inscrire(create Enrollment) ou se désinscrire(delete Enrollment) à un cours. le deleteenrollment set le cours juste à NULL le tuple n'est pas supprimé de la table. Un utilisateur ne peut pas s'inscrire à un cours auquel il est déjà inscrit où se désinscrire à un cours auquel il n'est pas inscrit. Tous les utilisateurs peuvent faire un grelotement pour un admin il renvoie la liste complète de tous les cours suivis par des utilisateurs. Pour un (normal User) il affiche la liste des cours suivis par l'utilisateur. Mettre à jour un enrollment ne fait pas sens dans la mesure où, cette table a pour clés primaires l'id du sujet et l'email de l'utilisateur. Si un sujet ou un utilisateur est mis à jour le tuple enrollment sera automatiquement mis à jour aussi.





