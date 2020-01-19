# API Authentication

### Objectifs 

Authentification est une application RESTful qui permet de gérer des comptes utilisateur. Un utilisateur est défini par : 
- une adresse email(clé primaire). </Br> 
- Un nom de famille. </Br> 
- un prénom. 
- un mot de passe : qui lui est attribué à la création de son compte mais qu'il pourra changer.
- un rôle : normaliser ou admin.
- Un status : bloqué ou débloqué.
 
 
### Détails techniques
 
la base de données(db_authentication) tourne dans un conteneur accessible via 192.168.99.100:3307 et contient juste une seule table `user_entity`. Nous avons choisi d'implementer le rôle directement dans cette classe car cela nous facilite la gestion des autorisations et droits d'accès.
les premières insertions se font via le fichier `data Tuf8`.  il est parsé et exécuté au lancement de l'application. Ainsi une fois le login fait et le token acquis on peut directement tester la pagination. 
l'api est accessible via http://192.168.99.100:8080/authentication/swagger-ui.html#/
 
 
### fonctionnalités 

Nous nous sommes calcé à l'exemple de gaps. les utilisateurs ne peuvent pas modifier leurs emails. Un utilisateur normal(sans les privilèges admin) ne peut que modifier son mot de passe. Un admin est capable de :
- créer, supprimer, mettre à jour les données d'un utilisateur.
- afficher tous les utilisateurs.
- bloqué et débloqué un utilisateur.

L'application expose 4 endpoints users-api-cntroller, update-password-controller, reset-password-controller, authenticate-contrôler.
 
 - `authenticate-controller`
 
 Permet à un utilisateur de s'authentifier. Il fournit ses credentials(email et mot de passe) et un token est généré. ce token lui permettra d'avoir access aux services de cette application et à ceux de la deuxiéme application.  

- `users-api-controller`

Pour avoir accès aux services de cet endpoint il faut avoir un token valide. Tous les utilisateurs peuvent avoir accès à la liste de tous les utilisateurs. Seuls les données minimales sont affichées(nom, prénom et rôle). Seul un administrateur a le droit de créer un nouvel utilisateur. Seul les champs firstname, lastname et rôle peuvent être mis à jour via le patch. la mise à jour du mot de passe de l'utilisateur ou de son status se fait de via des méthodes spécifiques. Seul lui a également le droit de supprimer un utilisateur. Il est possible de rechercher un utilisateur via son email.

- `reset-password-controller`

Mets à disposition une méthode update password qui permet à un utilisateur de setter son mot de passe. pour cela il devra fournir son ancien  et son nouveau mot de passe. Pour avoir été à cette méthode il faut bien sur s'être authentifié c'est-à-dire renseigner un token valide.

- `update-password-controller`
    
Mets à disposition une méthode reset password qui permet à un utilisateur de configurer un nouveau mot de passe s'il a oublié son ancien mot de passe. Pour cela il devra fournir le code alphanumérique qui lui a été envoyé au mail qu'il aura renseigné par `amt projet2@gmail.com`. il va donc de soi qu'il n'est donc pas neccesaire d'avoir un token pour pouvoir exécuter cette fonction.


