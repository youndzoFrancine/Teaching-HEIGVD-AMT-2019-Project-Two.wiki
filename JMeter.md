Tests de performances avec JMeter

Tests de performances avec JMeter


Tests de performances avec JMeter

Le script relatif aux tests de performance de notre application se trouve à la racine du projet **/JMeter/gestionCoursApi_v1.2.jmx**

Nous avons fait des tests avec un nombre d'utilisateur égal à 100 et un temps de latence 5s. Le Jwt est recuperé de maniére dynamique 
loop controller get users test boucler 1000 fois sur 100 utilisateurs et on teste les performances sur le getUser, pareils pour le getsubjects et le login.
les resultats sont consignés dans le summary report. les tests ont duré une quinzaine de minutes.


![](captures/testPerf.JPG)


![](captures/Statistiques.JPG)






