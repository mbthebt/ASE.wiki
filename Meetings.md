### #1 Meeting 13.11: Erste Projektbesprechung & Planung
* MVP: einfacher Emotionentracker, Abfrage über Uhr, Übersichtgraph auf Handy. Die Uhr frägt ab ob es einem "gut" oder "schlecht" geht. Die App zeigt einen Graph der Stimmung über die Woche an.
* Risiken: Kommunikation & Datenaustausch Uhr und Handy  
  
  
To Dos: 
- Herausfinden wie die Kommunikation zwischen Handy und Uhr funktioniert.

### #2 Meeting 19.11: Projektbesprechung mit Stakeholder
* Abstecken des genauen Projektumfanges
* Festlegung der Features:
* * einfacher Emotion Tracker
* * Abfrage über Uhr
* * Übersichtsgraph auf Handy
* * Graph der Stimmung über Tag/Woche/Monat
* mögliche Erweiterung:
* * einfaches Tagebuch
* * Herzfrequenz
* * GPS

### #3 Meeting 23.11: Gruppenbesprechung 
* Risikoeinschätzung
* Festlegung der verwendeten Smartwatch
* Möglichkeiten: Handyapp + Smartwatch App, Handyapp --> Notifications an Smartwatch
 
### #4 Meeting 26.11: Besprechung der Pecha Kucha Präsentation
* Erstellung der Folien mit Timer
* Generierung eines Handlungsstrangs
* Auswahl der Bilder
* Einstudieren der Präsentation mit Text

### #5 Meeting 04.12: Festlegung der Projektskizze
* Problemstellung
Die Möglichkeit die eigene Stimmung einzufangen und über einen längeren Zeitraum übersichtlich zu überwachen gestaltet sich mit aktuellen Applikationen schwierig.

* Projektkontext
Die Implementierung unseres Projekts erfolgt im Kontext des Affective Computing.

* Lösungsvorschlag
Unser Emotion Tracker, der den Gemütszustand mittels Smartwatch abfrägt, ist leicht und intuitiv zu bedienen bei gleichzeitigem Spaß an der Nutzung. Mit der gekoppelten Applikation auf dem Smartphone können passende Visualisierungen angesehen und Einstellungen vorgenommen werden.

* Nutzergruppen
* * Personen, die viele Termine haben, stark ausgelastet sind, viele Aufgaben jeden Tag erledigen müssen
* * Personen, die psychisch oft überfordert sind, ihre Emotionen nicht kontrollieren können, sich wenig motivieren können
* Systemkomponenten und technisches Konzept
Es werden zwei Apps erstellt. Eine für Android SmartWatches mit WearOS und eine App für Android Smartphones. Die Apps werden in Kotiln geschrieben. Für das Visualisieren der Emotionsdaten wird MPAndroidChart benutzt. Die Kommunikation zwischen Phone und Watch läuft über die DataLayerAPI.

* Potentielle Risiken
* * Optionales Pulsmessen des Nutzers ist wenig aussagekräftig und Möglichkeit der Messung ist nicht bei allen Smartwatches enthalten
* * Nutzer ist eventuell nicht gewillt, täglich mehrmals seine Stimmung einzugeben