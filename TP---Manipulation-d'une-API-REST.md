# RE213 : Réseaux et applications réparties
#  Manipulation d'une API REST (Webservice REST)

## Introduction

L'objectif de cette séance de TP est de mieux comprendre le fonctionnement des API et des webservices en pratique.
Pour cela, vous allez utiliser des webservices disponibles publiquement au travers d'API sur Internet, combiner plusieurs webservices, mettre en place une base de données locale accessible par une API REST, et enfin développer votre propre webservice.
Ce TP est volontairement peu guidé, car l'utilisation et le développement de webservices requiert toujours de se documenter. Ce TP est la version modifiée du TP initialement proposé par Simon Da Silva et Mathias Lacaud à l'Enseirb-Matmeca.


### Quels langages pour développer des webservices ?

La quasi-totalité des langages de programmation permettent de développer des webservices et d'ouvrir des API.  Le choix du langage est donc théoriquement une question de préférence personnelle ou de choix technologique de l'organisation dans laquelle vous travaillez. En pratique, certains langages sont plus adaptés que d'autres pour ce type de code. Personnellement, je préfère Flask (Python) ou Springboot(Java).
La Table ci-dessous donne un comparatif non exhaustif de langages permettant plus ou moins aisément de faire des webservices.

| Langages          | Approprié | Courant |
--------------------|-----------|---------|
Java (Spring...)  | V         | V          
Python (Flask...) | V         | X          
JavaScript (Node) | V         | V          
PHP               | X         | V            
Go                | V         | X         
C/C++             | X         | X          
.NET / C#        | V         | V       
Ruby (on rails)   | V         | X        
BASH              | X         | X      

Dans la suite de ce TP et pour le projet final du module, vous aurez le choix du langage et des technologies à utiliser pour certaines parties. Je vous conseille par exemple Java (certainement le plus courant en entreprise), ou Python pour lesquels je pourrais vous aider.
### Utiliser Swagger pour documenter son API
Développer une API c'est bien, mais une API bien documentée, c'est beaucoup plus swag.
Pour cela, on peut passer par plusieurs moyens.
Par exemple, Java propose la JavaDoc qui utilise une syntaxe particulière de commentaires pour documenter les classes et méthodes.
Certains plug-in permettent des choses similaires, comme SHFB dans Visual Studio, indépendamment du langage.
La solution la plus répandue pour les webservices et les API reste Swagger, qui a de multiples fonctionnalités, et notamment Swagger UI (https://github.com/swagger-api/swagger-ui).
Swagger permet également de générer une base de code à partir de la définition des requêtes, permettant d'accélérer sensiblement le temps de développement.
Dans ce TP, on vous demandera simplement de documenter votre API en utilisant Swagger UI, mais vous pourrez vous servir de la génération de code si vous le souhaitez.

Pour utiliser une API REST (et même SOAP), il n'est pas obligatoire de passer par un navigateur. 
L'outil en ligne de commande curl permet notamment d'effectuer des requêtes HTTP GET, POST, PUT et DELETE, couvrant ainsi toutes les différentes méthodes du style d'architecture REST.

**GET** : `curl http://hostname:port/resource`

**POST**: `curl -X POST http://hostname:port/resource`

**PUT**: `curl -X PUT http://hostname:port/resource`

**DELETE**: `curl -X POST http://hostname:port/resource`

Il est possible de passer des arguments, par exemple :

`curl -X PUT -d arg=val -d arg2=val2 http://hostname:port/resource`

Il est également possible de passer un couple login/password, par exemple :

`curl -X GET -u "USERNAME:PASSWORD" http://hostname:port/resource?param=xxxxx`

## Utiliser une API REST distante

Je vous propose d'utiliser une API REST permettant d'obtenir des informations sur la position des avions, leur identification, leurs destinations, et bien d'autres aspects, en temps réel ou non.

### Définition de l'API, paramètres et réponses

Nous utiliserons une API ouverte et gratuite mais avec une inscription obligatoire. Elle donne accès aux des ADS-B (Automatic dependent surveillance-broadcast) à l'échelle mondiale. Vous pouvez y ajouter votre ADSB si vous le souhaitez. Cette API est disponible à l'URL suivante : https://opensky-network.org/api/. Vous devez vous inscrire à l'adresse suivante : https://opensky-network.org/login.

Nous vous conseillons de vous entraîner à utiliser cette API en utilisant curl en ligne de commande dans un premier temps, à l 'aide de la [documentation](https://openskynetwork.github.io/opensky-api/rest.html) des paramètres et des réponses. L'utilisation de cette API nécessite un couple nom d'utilisateur/mot de passe que vous pourrez obtenir après la création d'un compte utilisateur. L'utilisation anonyme est fortement limitée.

### Exercice
1. Utilisez l'API OpenSky et recupérer tous les états de vols. `GET /states/all`. Pour bien comprendre la réponse à cette requête, reportez vous à la documentation. 

`curl -u "username:password" -s "https://opensky-network.org/api/states/all"`

2. En vous référant à la documentation associée, cherchez les vols au dessus de la France, c'est à dire, de Calais à Perpignan. Pour ce faire, utilisez les paramètres de latitude et de longitude suivants : 50.993,1.736;42.488,3.076. Pour, trouver les vols au-dessus d'une zone géographique, utilisez : GET /states/all suivi des paramètres.

3. Cherchez les vols à destination de l'aéroport de Bordeaux Mérignac (code icao **LFBD**) sur la période du mois de novembre 2021. L'API d'OpenSky ne donne les informations que sur maximum 7 jours. Pour avoir les informations sur un mois, faites des requêtes successives de 7 jours. Prenez le soin sauvegarder les réponses dans un fichier _json_. Ensuite vous pourrez effectuer davantage de requêtes sur ce fichier en utilisant Python par exemple. 
Les paramètres de date de cette requête comme indique la documentation sont au format epoch unix. Vous devrez convertir les dates en epoch. Voici un site qui permet de réaliser une telle conversion : https://www.epochconverter.com/.

4. Cherchez dans les réponses si un appareil avec l'icao24 **** (Flight Number) et dont le constructeur de l'avion est **Boeing** (manufacturer) est présent. Pour ce faire, trouvez l'appareil avec son icao24, puis interrogez la base des aéronefs à cette adresse : https://opensky-network.org/aircraft-database (ce n'est pas une API, plutôt une page web qui renvoyée).

Réessayez en changeant l'aéroport de départ (au choix) et de destination.
