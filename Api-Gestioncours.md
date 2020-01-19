# API GestionCours

### Objectifs 

GestionCours est une application RESTful qui permet la gestion des cours. Un cours peut avoir un ou plusieurs laboratoires. Un cours(Subject) est définit par son ID, son nom et son nombre de crédits etcs. Un utilisateur peut s'incrire à zero ou plusieurs cours d'ou la table Enrollments qui a pour clé primaire l'ID du cours suivi et l'adresse email de l'utilisteur qui s'inscrit à un cours. 
 
### Détails techniques
 
la base de données(gestioncours) tourne dans un conteneur accessible via 192.168.99.100:3308 et contient les tables citées plus haut : `subject_entity`,`enrollment_entity` et `labos`. 
les premières insertions ..... se font via le fichier `data.sql`.  Il est exécuté au lancement de l'application. Ainsi une fois le login fait et le token acquis on peut directement tester la pagination. 
l'api est accessible via http://192.168.99.100:8081/gestioncours/swagger-ui.html#/

 
### fonctionnalités 

L'application expose trois endpoints et pour pouvoir executer toutes les méthodes il faut fournir un token valide.

 - `labos-api-controller`

Seuls un utilisateur avec le role admin peut créer, supprimer et mettre à jour un labo. 

- `subjects-api-controller`


- `enrollments-api-controller`

Tous les utilisateurs peuvent s'inscrire(createEnrollment) ou se desincrire(deleteEnrollment) à un cours. Un utilisateur ne peut pas s'inscire à un cours auquel il est deja inscrit ou se desinscrire à un cours auquel il n'est pas inscrire. Tous les utilisateurs peuvent faire un getEnrollment pour un admin il renvoit la liste compléte de tous les cours suivis par des utilisteur. Pour un (normalUser) il affiche la liste des cours suivis par l'utilisateur. Mettre à jour un Enrollment ne fait pas sens dans la mesure ou, cette table a pour clés primaire l'id du sujet et l'email de l'utilisateur. Si un sujet ou un utilisateur est mis à jour le tuple enrollment sera automatiquement mis à jour aussi.

Mets à disposition une méthode 




