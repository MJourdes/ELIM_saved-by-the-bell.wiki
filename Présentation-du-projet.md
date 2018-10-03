# SAUVÉ PAR LE GONG
##### Groupe 1 - Zaki BEROUK, Thibaut GONNIN, Marc JOURDES

**Idée :** Fournir une application qui permet à l’utilisateur de le prévenir de quand partir de sa position ou son domicile pour ses événements de son agenda tout en prenant en compte le trafic.

#### Ressources potentielles
- [Directions API - Google](https://developers.google.com/maps/documentation/directions/start) (200$ d’utilisation gratuite par mois)
- [Calendar API - Google](https://developers.google.com/calendar/) (gratuit)
- [Traffic API - Bing](https://msdn.microsoft.com/en-us/library/hh441725) (Gratuit)
- [Firebase](https://firebase.google.com/) (gestion base de donnée utilisateur, notifications etc…)

  

## Description Scénarios/Usages
#### Utilisateur(s) 
**Michel** est cadre travaillant dans une technopôle. Il se rend au travail en voiture et se retrouve souvent dans des bouchons est en retard. Il a parfois des réunions importantes (et il ne tolère pas le retard) qui ne sont pas toujours à son lieu de travail. ( ⇒ Minimum Viable Product)

**Titouan** est étudiant et n’a pas de permis. Il n’aime pas faire du vélo car il transpire en arrivant. Il privilégie les transports, et s’il n’a pas le choix, la marche.

**Pascal** est très populaire. Il se fait souvent arrêter sur la route et peut se retrouver en retard même si il part à l’heure. ( ⇒ Introduction pour l’apprentissage des habitudes ou des événements redondants chez un utilisateur pour générer un offset)

### Récits utilisateur 

 - **En tant** que Michel,
   **Je veux** une application qui me prévienne à l’avance quand partir
   **Afin** d’avoir le temps de me préparer avant de partir.
   
 - **En tant** que Pascal,
   **Je** veux une application qui apprenne de mes habitudes
   **Afin** d’avoir une notification au bon moment pour que je puisse me préparer.
   
 - **En tant** que Titouan,
   **Je veux** pouvoir préciser mes moyens de transports favoris
   **Afin** d’avoir des suggestions du meilleurs choix en fonction de l’état du trafic
   
 - **En tant** que Michel,
   **Je veux** être alerté si un itinéraire plus court existe par rapport à mon trajet habituel
   **Afin** de gagner du temps. (en effet un utilisateur peut emprunter un chemin par habitude qui n’est pas le plus court, on peut lui
   suggérer l’itinéraire)

## Description architecture (fonctionnelle):

### 1 - Collecte d’infos
L’application aidant l’utilisateur à se déplacer efficacement en fonction de son emploi du temps et de sa position, une connexion au compte google de l’usagers est nécessaire. En effet le but est de récupérer les différents rendez-vous pour que l’application puisse automatiquement émettre une notification.

L’application devra pouvoir traiter la position GPS de l’utilisateur pour pouvoir calculer dynamiquement le temps de trajet nécessaire pour le prochain rendez-vous prévu. Pour l’aider au mieux l’application posera des questions pour mieux comprendre les habitudes de l’usagers ( moyen de transport favoris, moyen de transports envisageable, …).

D’autres informations intéressantes peuvent être collectées pour la partie apprentissage : durée théorique du trajet et durée réelle mesurée, détection des pauses prolongées, positions GPS empruntées pour savoir si l’itinéraire court a été emprunté.

### 2 - Stockage et traitements (Alglib, services in the cloud)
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

### 3 - Retour d’infos vers l’usager
L’usager va recevoir des notifications via son téléphone. Cette dernière lui permettra de savoir quel rendez-vous est imminent et le temps qu’il lui reste avant de se mettre en route. Pour avoir plus d’informations, il suffit de cliquer sur la notification pour pouvoir récupérer en plus des informations précédentes :
-   Les différents moyens de locomotion
-   Les temps de trajet pour chaque moyen de locomotion
-   Le moyen de locomotion suggéré


### 4 -  Choix techniques, justifications, faisabilité
Nous avons décidé de créer une application android notamment à cause de la simplicité d’accès, d’une part à la connexion automatique à un compte google et d’une autre part à la localisation GPS.

## Méthode Agile
Pour ce projet nous comptons fonctionner par sprint (ou itération). Le premier sprint aura pour objectif de produire un MVP. (que nous détaillerons plus bas) Puis de le montrer à notre client. (M. Tigli dans notre cas) et d’échanger avec lui afin de s’assurer que nous soyons sur la bonne voie.  
Le second sprint aura pour but d’introduire l’apprentissage (collecte de données utilisateurs et préférences), et la gestion des données sur l’appareil (établissement d’une petite base de données en cache), ainsi que de nouvelles fonctionnalité (préférences de transport etc…).  
Le troisième sprint contiendra l’intégration complète de l’apprentissage.

## MVP
Pour notre MVP nous voulons mettre en place le système prenant en compte le cas le plus simple possible d’utilisation. Le but est de proposer à l’utilisateur de se connecter via son compte google pour pouvoir récupérer son agenda. Une fois connecté, l’application récupère les données utile à son fonctionnement et les met à jours une fois toutes les 12h. Pour ce MVP on part du principe que l’utilisateur utilise forcément une voiture et qu’il part directement de sa position GPS (pas besoin de se déplacer à pied jusqu’à sa voiture). La notification est alors envoyé lorsque l’utilisateur doit partir pour arriver exactement à l’heure.

### Problématique pour l’apprentissage 
L’apprentissage risque de prendre du temps avant d’avoir un résultat probant car chaque personne agit différemment pour ces trajets. Il faudra donc un temps d’adaptation à l’application pour pouvoir fournir le meilleur temps de départ possible.  
D’un point de vue matériel, il va falloir vérifier la disponibilité des capteurs du téléphone pour pouvoir récupérer des informations sur les déplacements de l’utilisateur. On peut notamment penser à l’accéléromètre/gyroscope qui pourrait nous permettre de savoir si il marche ou si il est en voiture.  
Dans un second temps, l’application apprendrait d’elle même quelle modalité doit être emprunté par l’usager pour éviter un retard potentiel. A l’aide d’un arbre décisionnel, nous serions capable de savoir quelles moyens rendraient l’utilisateur en retard et donc décider au mieux du moyen de transport à prendre.

  

## Diagramme
![](http://s1.bild.me/bilder/110417/1521210ELIM_diagram_1_.png)