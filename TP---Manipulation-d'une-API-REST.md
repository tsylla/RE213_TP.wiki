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
