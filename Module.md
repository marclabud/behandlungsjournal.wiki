
|Nr   |Modul            |Beschreibung                                        |Mandatory    |
|-----|-----------------|----------------------------------------------------|-------------|
|1    |Basis Security   |Sicherheit und Datenschutz der Lösung               |ja           |
|2    |	User            |Eingabe der User und Rollen.Rollen sind Tierarzt, Tierhalter, Tierarztassistent(TPA), Tierpfleger. |ja           |
|3    |[Behandlungsjournal] (https://github.com/marclabud/behandlungsjournal/wiki/modul-behandlungsjournal)     |Behandlungsjournal in verteilten Rollen führen, Informationen sammeln. Der Tierarzt erstellt aufgrund der Diagnose einen Behandlungsplan, der "Tierpfleger" setzt den Behandlungsplan im Behandlungsjournal um.	|ja |          
|4	 | Benachrichtigungen	 |Für ausgewählte Ereignisse (z.B. Tier wurde gefüttert) werden Benachrichtigungen erstellt. |	ja |
|5	 |Übersichten |	Übersichtslisten von Behandlungsplänen von Tierärzten (Meine Behandlungsjournale). Sortier- und Filterfunktionen.	 |ja |
|6	 |Rating	 |Die Ausprägungen der Indikatoren können per Rating bewertet werden. Bsp. Wieviel hat das Tier gefressen ? Wie wird die Entwicklung des Körpergewichts beurteilt ? |	Ja |
|7 |	Test	 |Modul für Unit-Tests mit jasmine. |	ja |

Modul 1: Oauth 2.0 ? Welches Modul für nodejs.
passportjs
node-oauth2-server