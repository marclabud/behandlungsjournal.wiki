# behandlungsjournal

## patient
### @patientlist
### @patientdetail

## journal
Das journal ist die Hauptkomponente des Behandlungsjournals. 
* Jedes Behandlungsjournal hat ein Beginn-Datum und ein Ende-Datum.
* Das Beginn- und das Ende-Datum können bearbeitet werden.
* Es gibt genau ein gültiges Behandlungsjournal für den aktuellen Zeitraum.
* Es gibt für jedes Tier in Behandlung 1 bis n Behandlungsjournale.
* Jedes Behandlungsjournal enthält 0 - n Medikamente
* Jedes Behandlungsjournal enthält 1 - n Indikatoren.

## medikament
### @medikamentlist
### @medikamentdetail

## indikator
Der Default-Indikator ist der Allgemeinzustand des Patienten.
### @indikatorlist
### @indikatordetail