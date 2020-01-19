## API GestionCours

Pour pouvoir tester notre API GestionCours avec Cucumber. Nous avons implementer 3 features:

	- subject.feature
qui contient les scenarios de test du POST,GET,UPDATE et DELETE d'un Subject

	- labo.feature
qui contient les scenarios de test du POST,GET,UPDATE et DELETE d'un Labo

	- enrollment.feature
	
qui contient les scenarios de test du POST,GET et DELETE d'un Enrollment

Nous avons transformés ces scenario en test automatisés avec les differents steps:

	- LaboSteps 
	- SubjectSteps
	- EnrollmentSteps
	- ShareSteps:  Cette classe permet d'implementer les scenarios commun au different features tel que le test du code de status car c'est le numero du code de status qui change à chaque scenario.

Pour Factoriser le code et ne pas modifié l'environnement à chaque fois, nous avons dans la classe Environnement definit les propriétés utilisable par chaque scenario.

## API Authentication
Pour pouvoir tester notre API GestionCours avec Cucumber. Nous avons implementer 3 features:

	- UserAuthenticate.feauture
qui contient les scenarios de test d'un utilisateur  qui se logge avec des credentials corrects et incorrects. 

Remarque: Nous avons pas pu implementer tester tous les scenarios souhaités. 