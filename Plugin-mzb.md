## Idee
Es soll eine BZM in eCamp erfasst werden können. 
Look und Feel stell ich so vor, dass man in einem Kopf die allgemeinen Angaben machen kann:
* Routenname
* Marschgeschwindigkeit
* Höhenmeter-Faktor (Std 0.1lkm / 100m)
* Bewegungsmittel (Zu Fuss, Velo, ...)

Anschliessend sollen die auszuweisenden Wegpunkte erfasst werden. 
Das sind jene, welche dann auch auf der tabellarischen Zusammenstellung erscheinen.
* Pos (incremental)
* Name
* Koordinaten
* Höhe
* Pausenzeit
* Explicit = true

Nach dem Erfassen der groben Wegpunkte, sollen anschliessend die Luftlinien auf den Weg gezogen werden können. Daraus entstehen weitere Wegpunkte, welche auf der Zusammenstellung jedoch nicht explizit ausgewiesen werden.
* Pos (automatisch anpassen)
* Name = ""
* Koordinaten
* Höhe
* Pausenzeit = 0
* Explicit = false

Dies soll alles auf der Karte (map.search.ch oder maps.google.ch) per Click sowie Drap und Drop möglich sein.


## Benötigte Karten
Auf grund der Koordinaten aller Wegpunkte soll angezeigt werden, welche Karten für diese Route gebraucht werden. Zu jedem Vorschlag soll der Nutzer eine Anzahl erfassen können. Zudem soll er auch Karten hinzufügen können, welche nicht dem Vorschlag entsprechen.

Zudem soll eine Check-Funktion die Wegpunkte, rot/grün einfärben - je nach dem, ob eine Karte für diesen Wegpunkt erfasst wurde.


## UML
![UML](http://yuml.me/0d22e1bb.svg)