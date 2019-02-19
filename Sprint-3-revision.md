# Sprint 3

L'objectif du sprint 3 est le déploiement du serveur permettant la récupération des événements crée par l'utilisateur. 

## Implémentation

Nous avons créé un web API pour stocker les informations des événements de l'utilisateur à défaut de ne pas pouvoir utiliser le Google Calendar comme initialement prévu.
Pour mettre en place le serveur, il vous faut suivre les étapes suivantes.

1. installer Node Red 
```
npm install node-red
```
2. installer le package node-red-node-sqlite pour pouvoir gérer les bases de données sqlite
```
npm i node-red-node-sqlite
```
3. lancer node red et accéder à l'éditeur à l'adresse localhost:1880
```
node-red
```
4. importer le flow suivant
```
[{"id":"b7e8b44a.9862f8","type":"tab","label":"Flow 1","disabled":false,"info":""},{"id":"bed76d6d.bbd46","type":"function","z":"b7e8b44a.9862f8","name":"Insert data","func":"var d = new Date();\nd = d.getTime();\nmsg.topic = 'INSERT INTO sqlite (name, date, location, description, departureTime) VALUES ( ' +'\"'+ msg.payload.name +'\"'+ ', '+ '\"'+ msg.payload.date +'\"' + ', '+ '\"'+ msg.payload.location +'\"' + ', '+ '\"'+ msg.payload.description +'\"' +', '+ '\"'+ msg.payload.departureTime +'\"' +')';\nreturn msg;","outputs":1,"noerr":0,"x":450,"y":200,"wires":[["e0ceb5b0.3f1bd8"]]},{"id":"b3680955.de7f78","type":"function","z":"b7e8b44a.9862f8","name":"Create a table","func":"// create an database for storing {data, time} as strings per entry\n\nmsg.topic =\"CREATE TABLE sqlite (name TEXT [ NOT NULL ],date TEXT [ NOT NULL ],location TEXT [ NOT NULL ],description TEXT [ NOT NULL ],departureTime TEXT [ NOT NULL ])\";\nreturn msg;\n","outputs":1,"noerr":0,"x":456,"y":144,"wires":[["e0ceb5b0.3f1bd8"]]},{"id":"cd974369.dda8b","type":"inject","z":"b7e8b44a.9862f8","name":"-> CREATE","topic":"","payload":"","payloadType":"num","repeat":"","crontab":"","once":false,"onceDelay":"","x":270,"y":100,"wires":[["b3680955.de7f78"]]},{"id":"e0ceb5b0.3f1bd8","type":"sqlite","z":"b7e8b44a.9862f8","mydb":"5009226.b6245dc","sql":"","name":"sqlite","x":682,"y":239,"wires":[["6d141c58.40b174","28d4aa5b.efb486"]]},{"id":"45dd5e9d.a838","type":"function","z":"b7e8b44a.9862f8","name":"Select all","func":"msg.topic = \"SELECT * FROM sqlite\";\nreturn msg;","outputs":1,"noerr":0,"x":439,"y":264,"wires":[["e0ceb5b0.3f1bd8"]]},{"id":"6d141c58.40b174","type":"debug","z":"b7e8b44a.9862f8","name":"","active":true,"console":"false","complete":"false","x":835,"y":238,"wires":[]},{"id":"1de19645.96fbda","type":"function","z":"b7e8b44a.9862f8","name":"Drop the table","func":"msg.topic =\"DROP TABLE sqlite\";\nreturn msg;","outputs":1,"noerr":0,"x":460,"y":319,"wires":[["e0ceb5b0.3f1bd8"]]},{"id":"d0d77011.80b23","type":"inject","z":"b7e8b44a.9862f8","name":"-> DROP","topic":"","payload":"","payloadType":"num","repeat":"","crontab":"","once":false,"x":262,"y":317,"wires":[["1de19645.96fbda"]]},{"id":"e99a0a0e.91f168","type":"http in","z":"b7e8b44a.9862f8","name":"","url":"/elim","method":"get","upload":false,"swaggerDoc":"","x":60,"y":260,"wires":[["45dd5e9d.a838"]]},{"id":"4197d0b4.58068","type":"http in","z":"b7e8b44a.9862f8","name":"","url":"/elim","method":"post","upload":false,"swaggerDoc":"","x":60,"y":200,"wires":[["bed76d6d.bbd46","9992e1fe.5a05e"]]},{"id":"28d4aa5b.efb486","type":"http response","z":"b7e8b44a.9862f8","name":"","statusCode":"","headers":{},"x":830,"y":300,"wires":[]},{"id":"9992e1fe.5a05e","type":"debug","z":"b7e8b44a.9862f8","name":"","active":true,"tosidebar":true,"console":false,"tostatus":false,"complete":"true","x":210,"y":160,"wires":[]},{"id":"5009226.b6245dc","type":"sqlitedb","z":"","db":"/tmp/sqlite2","mode":"RWC"}]
```
5. créer la table à l'aide de l'input "CREATE"

![node-red flow](https://image.noelshack.com/fichiers/2019/08/2/1550606633-capture-d-ecran-de-2019-02-19-21-03-29.png)