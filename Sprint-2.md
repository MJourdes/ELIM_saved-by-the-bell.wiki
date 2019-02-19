# Sprint 2

L'objectif du sprint 2 est la mise en place de la récupération des données utilisateurs, de ses préférences, et la génération de ses données.

## Implémentation
Nous avons créé une nouvelle vue qui permet de choisir le moyen de transport utilisé, et de démarrer l'enregistrement des données. Cette information indiquée avant l'enregistrement permettra de labellisé le set de données. Nous récupérons des informations les capteurs accéléromètre et gyroscope.

|Capteur         | Valeur       | Unité  |
|----------------|--------------|--------|
|Accéléromètre   | [Ax, Ay, Az] |$m/s^2$ |
|Gyroscope       | [Gx, Gy, Gz] |$rad/s$ |

Le fichier obtenu en sortie ressemble à ça (cf. capture d'écran ci-dessous), le fichier est formaté de la sorte : 
`Moyen de transport, Ax, Ay, Az, Gx, Gy, Gz` 

![Sortie de la collecte des données](https://image.noelshack.com/fichiers/2019/08/2/1550597235-2019-02-19-18h02-50.png)


## Collecte des données

Une fois cette fonctionnalité ajoutée, nous sommes entrée dans une phase de collecte des données, nous avons fait plusieurs enregistrement sur un même trajet donné qu'on a répété à pied et en voiture jusqu'à avoir un set de données satisfaisant à donner à notre algorithme de **SVM**.