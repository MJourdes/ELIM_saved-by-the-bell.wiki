# Description architecture (fonctionnelle):

## Diagramme de flux de données
![](http://s1.bild.me/bilder/110417/7238340ELIM_diagram_1_.png)

## 1 - Collecte d’infos
L’application aidant l’utilisateur à se déplacer efficacement en fonction de son emploi du temps et de sa position, une connexion au compte google de l’usagers est nécessaire. En effet le but est de récupérer les différents rendez-vous pour que l’application puisse automatiquement émettre une notification.

L’application devra pouvoir traiter la position GPS de l’utilisateur pour pouvoir calculer dynamiquement le temps de trajet nécessaire pour le prochain rendez-vous prévu. Pour l’aider au mieux l’application posera des questions pour mieux comprendre les habitudes de l’usagers ( moyen de transport favoris, moyen de transports envisageable, …).

D’autres informations intéressantes peuvent être collectées pour la partie apprentissage : durée théorique du trajet et durée réelle mesurée, détection des pauses prolongées, positions GPS empruntées pour savoir si l’itinéraire court a été emprunté.

## 2 - Stockage et traitements (Alglib, services in the cloud)
Le stockage des données utilisateurs peut se faire directement sur l’appareil (on peut envisager également d’utiliser une solution comme firebase pour gérer ces données).

Pour le traitement, on aurait un apprentissage supervisé en amont qui va prendre les données sur le déplacement de l’utilisateur (accéléromètre). Les labels utilisés sont les différentes modalités (voiture, vélo, à pied). L’objectif est de pouvoir intégrer dans l’équation le temps de de trajet de l’utilisateur de chez lui jusqu’à sa voiture. De cette manière on peut diminuer le risque de retard de l’usager.  
Grâce à ces données on peut former un arbre de décision pour suggérer l’utilisateur de la meilleur modalité pour ne pas être en retard. Cet arbre est généré en fonction du temps mis lors des expériences passées et du temps théorique avec chaque modalité.

Définition du vecteur :  
Récupération toutes les x secondes.  
Raw data  
* Ax, Ay, Az accéléromètre
* Rx, Ry, Rz gyroscope  

Ajout de features  
* Moyennes sur les valeurs récupérées (2 par 2, 3 par 3, 5 par 5, total)

## 3 - Retour d’infos vers l’usager
L’usager va recevoir des notifications via son téléphone. L'application lui permettra de savoir quel rendez-vous est imminent et le temps qu’il lui reste avant de se mettre en route. Pour avoir plus d’informations, il suffit de cliquer sur la notification pour pouvoir récupérer en plus des informations précédentes :
-   Les différents moyens de locomotion
-   Les temps de trajet pour chaque moyen de locomotion
-   Le moyen de locomotion suggéré


## 4 -  Choix techniques, justifications, faisabilité
Nous avons décidé de créer une application android notamment à cause de la simplicité d’accès, d’une part à la connexion automatique à un compte google et d’une autre part à la localisation GPS.