# Contenu des sprints
Pour ce projet nous comptons fonctionner par sprint (ou itération). Le premier sprint aura pour objectif de produire un MVP. (que nous détaillerons plus bas)  Puis de le montrer à notre client. (M. Tigli dans notre cas) et d’échanger avec lui afin de s’assurer que nous soyons sur la bonne voie. 

## Diagramme de Gantt
<a href="http://s1.bild.me/bilder/110417/3218951ELIM_Project.png" target="_blank" rel="noopener noreferrer"><img src="http://s1.bild.me/bilder/110417/thumb_3218951ELIM_Project.png" border="1" title="Kostenlos Bilder und Fotos hochladen" ></a>

## Sprint 1 - MVP
Pour notre MVP nous voulons mettre en place le système prenant en compte le cas le plus simple possible d’utilisation. Le but est de proposer à l’utilisateur de se connecter via son compte google pour pouvoir récupérer son agenda. Une fois connecté, l’application récupère les données utile à son fonctionnement et les met à jours une fois toutes les 12h. Pour ce MVP on part du principe que l’utilisateur utilise forcément une voiture et qu’il part directement de sa position GPS (pas besoin de se déplacer à pied jusqu’à sa voiture). La notification est alors envoyé lorsque l’utilisateur doit partir pour arriver exactement à l’heure.

## Sprint 2
Le second sprint aura pour but d’introduire l’apprentissage (collecte de données utilisateurs et préférences), et la gestion des données sur l’appareil (établissement d’une petite base de données en cache), ainsi que de nouvelles fonctionnalité (préférences de transport etc…).

## Sprint 3
Le troisième sprint contiendra l’intégration complète de l’apprentissage.

# Outils
## Outils de développement : Android natif
Nous avons décidé de créer une application android notamment à cause de la simplicité d’accès, d’une part à la connexion automatique à un compte google et d’une autre part à la localisation GPS.
## Outils de déploiement et APIs
Liste des différentes API à notre disposition
- [**Directions API - Google**](https://developers.google.com/maps/documentation/directions/start) (200$ d’utilisation gratuite par mois)
- [**Calendar API - Google**](https://developers.google.com/calendar/) (gratuit)
- [Traffic API - Bing](https://msdn.microsoft.com/en-us/library/hh441725) (Gratuit)
- [Firebase](https://firebase.google.com/) (gestion base de donnée utilisateur, notifications etc…)