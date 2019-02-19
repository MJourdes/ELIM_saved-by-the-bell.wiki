# Sprint 1 

L'objectif du sprint 1 est l'implémentation du **M**inimum **V**iable **P**roduct. 
Pour notre MVP nous voulons mettre en place le système prenant en compte le cas le plus simple possible d’utilisation. Le but est de proposer à l’utilisateur de se connecter via son compte google pour pouvoir récupérer son agenda. Une fois connecté, l’application récupère les données utiles à son fonctionnement et les met à jour une fois toutes les 12h. 
Pour ce MVP on part du principe que l’utilisateur utilise forcément une voiture et qu’il part directement de sa position GPS (pas besoin de se déplacer à pied jusqu’à sa voiture). La notification est alors envoyé lorsque l’utilisateur doit partir pour arriver exactement à l’heure.

## Production

Le MVP obtenu à la fin du sprint 1 permettait à l'utilisateur de créer des rendez-vous dans un agenda propre à l'application en indiquant des informations sur l'événement : 

 - Date
 - Heure
 - Nom de l'événement
 - Lieu
 - Description de l'événement (facultatif)

A partir de ces informations *Saved by the bell* calcule le temps de trajet depuis le lieu où a été créé l'entrée dans l'agenda au lieu de l'événement et l'affiche sur la page d'accueil qui énumère liste les rendez-vous contenu dans l'agenda.
Le calcul de la durée du trajet se fait grâce à l'API Direction de Google, par défaut l'application considère que l'utilisateur se rendra à son rendez-vous en voiture.

## Problèmes rencontrés

Nous avons choisi d'implémenter une base de données ainsi que toute la gestion des requêtes dans cette base afin d'avoir un produit à présenter car nous avons été heurtés à de nombreuses difficultés pour accéder aux divers Agenda déjà existants. (l'agenda Android propre à l'OS et Google Calendar)
En effet nous avons rencontré des problèmes de sécurité et d'autorisation nous empêchant d'accéder et de manipuler les agendas aussi facilement qu'avant le SDK 23. Pour ne pas perdre plus de temps nous avons mis en place une base de donnée locale pour avancer et présenter une preuve de concept lors de la première démonstration.