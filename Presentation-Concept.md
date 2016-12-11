##Thema vorstellen                      1 min
Einführung Behandlungsjournal Marc

https://github.com/marclabud/behandlungsjournal/wiki

Vom geforderten Dokument aus der Tierarzeimittelverordnung zur online-Lösung.

Tierarzeimittelverordnung
https://www.admin.ch/opc/de/classified-compilation/20030705/index.html




##Besonders gut gelöst                  3 min

###Mean-stack     Michel 30 sek
https://github.com/marclabud/behandlungsjournal/wiki/Development#Technology%20stack

###open-api swagger Marc 30 sek

Open API Initiative (OAI) bietet eine programmiersprachen 
unabhängige Spezifikation und ein Framework für die Beschreibung von Web-API's an.

Editor mit swagger.yaml für Projekt anzeigen

https://github.com/marclabud/behandlungsjournal/wiki/Swagger-setup

Online-Doku vom Projekt anzeigen

https://marclabud.github.io/behandlungsjournal-api-docs/

Testserver:
https://github.com/BigstickCarpet/swagger-server

Weiterführende Links
https://www.openapis.org/

http://swagger.io/introducing-the-open-api-initiative/

### Design Offline, Component Communication and Component Composition Michel 1 min
https://github.com/marclabud/behandlungsjournal/wiki/Design

###service any to any Marc 30 sek

Einstiegsbeispiel angular.io

https://angular.io/docs/ts/latest/cookbook/component-communication.html#!#bidirectional-service

Einsatz in der Patientenkomponente zum Senden und Abonieren des ausgewählten Patienten.

### Rollenkonzept  Michel 30 sek
https://github.com/marclabud/behandlungsjournal/wiki/Security#Authorization

### JsonWebToken Marc  30 sek
https://github.com/marclabud/behandlungsjournal/wiki/Security#Authentication
https://jwt.io/

##Anders machen   Marc                        1 min

###Frameworks nach Release 2.0 einsetzen
Viel Forschungszeit bei Wechsel der RC.x version.

###Lernprojekt für Angular 2: So ok.
Für produktive Fragestellung auch andere Lösungen in Abhängigkeit von der Problemstellung prüfen.
Komponenten-Umfeld noch im Entstehen...

"Wenn ich hämmern kann, sehen alle Probleme wie ein Nagel aus." 

###OpenSource:

Entscheidung für Componenten erfordert Wissen über den Context (Framework und Technologie).
Funktionsweise ist im sourcecode offengelegt.
Mit Einstiegswissen in den Context ist das Analysen und das Bewerten der Componente zeitaufwendig.

Beispiel Angular 2 Datepicker.

https://github.com/marclabud/behandlungsjournal/wiki/Dates


gelernt Michel                                  1 min
uebing im fehlersuchen in angular 2.
build testing im aktuellen javastack
unit test mit angular testbed
Testserver
 
kleine demo                             3 min
rollenkonzept userliste   1min Michel
1-2 Patientenprozess zeigen 1min Marc
cache über local-storage zeigen. 1min Michel

How it feels to learn javascript today in den Abspan.Bild und link.

https://hackernoon.com/how-it-feels-to-learn-javascript-in-2016-d3a717dd577f#.gql7fg860

To Do Michel fragen dauer
##Project Features:

###Mean-Stack

###Metrics
xxx Components, base-services, 

###Security
with Jason Web Tokens 
Role Concept

###Responsiveness

###Offline Modus
- Design

###Building Components
- Component Composition Range Picker (Component Dauer, Häufigkeit)
- Communication between Components:
 - Parent/Child: @Input
 - Child/Parent: @Output
 - Any/Any: Observable (MessageService)

###Open Api Interface with Swagger

##What we learnt:

Size of Components is getting smaller over Project Duration.

It is still javascript: 

If you get long error-messages and you have no clue, check your templates for typos in variable names and correct syntax.

## Tests
Test Driven Approach needs Mastering of Technology as precondition. 
If you are learning a framework like angular with complex Testbed setup and only a few examples, you won't do it.
 

## Angular 2
cool framework for complex webapplications, 
but hard to learn: 
you can't google yet to find solutions for issues

Angular 2 is no silver bullet, 
check other frameworks like durandel, ember , meteor depending on the requirements of your project.


