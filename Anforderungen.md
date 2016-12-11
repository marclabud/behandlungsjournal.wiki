# Fachliche Anforderungen
Für die möglichst gute Genesung eines kranken Tieres wird durch den Tierarzt nach der Diagnose ein Behandlungsjournal erstellt.
Das Behandlungsjournal wird vom "Tierpfleger" während der Therapie geführt. Es unterstützt den Tierpfleger bei der Pflege und dokumentiert die Durchführung der Therapie bis zum nächsten Termin mit dem Tierarzt.

Das Behandlungsjournal wird von der Rolle „Tierpfleger“ während der Therapie geführt. Die Rolle „Tierpfleger“ ist abhängig vom Behandlungsort des Tieres. Hält sich das Tier in der Tierarztpraxis auf, erfolgt die Pflege durch die Mitarbeiterinnen der Tierarztpraxis. Hält sich das Tier beim Tierhalter auf, erfolgt die Pflege durch den Tierhalter.

## Das Behandlungsjournal
Das Behandlungsjournal
- enthält den Namen und die Krankheit des Tieres
- die verordnete Medikation für das Tier. Eine Grundlage für die Medikation des Behandlungsjournals ist die Tierarzneimittelverordnung TAMV von 2004 (mit Änderung vom März 2010).
- die Erfassung des Allgemeinzustandes des kranken Tieres
- die Erfassung von Indikatoren für die Bewertung des Therapieverlaufs

![Muster Behandlungsjournal](https://github.com/marclabud/behandlungsjournal/blob/master/docs/docs/bhjournal.jpg)

## Module
[Modul-Übersicht](https://github.com/marclabud/behandlungsjournal/wiki/Module)

[Modul Behandlungsjournal](https://github.com/marclabud/behandlungsjournal/wiki/Modul-Behandlungsjournal)

## [Rollen] (https://github.com/marclabud/behandlungsjournal/wiki/Rollen)

## [Indikatoren] (https://github.com/marclabud/behandlungsjournal/wiki/Indikatoren)

# Technische Anforderungen
* Das Behandlungsjournal wird online als SPA im Browser angeboten.
* Es werden die aktuellen Browser Chrome und Edge in der Auflösung für Desktop , Tablet und Smartphone unterstützt. Optional wird der Safari für das IPhone 6 unterstützt. CSS-Flexboxes werden im View eingesetzt.
* Als Framework für die SPA wird Angular 2 verwendet. Der (Daten-)Service greift über eine REST-API auf den Server zu. Die * REST-API wird für das Behandlungsjournal und das User Management verwendet werden.
* Für die Erstellung der Dev-, Test- und Produkionsversion wird der Taskrunner GULP eingesetzt werden.

## Software-Architektur

![Architektur](https://github.com/marclabud/behandlungsjournal/blob/master/docs/architektur.jpg)