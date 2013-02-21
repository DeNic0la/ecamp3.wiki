In einem erster Schritt werden wir eine API zur Verfügung stellen, welche ausschliesslich zum lesen von Daten dienen wird. Erweiterungen sind natürlich denkbar, geniessen jedoch im Moment nicht die entsprechende Priorität.

Die API wird unter der URL http://api.ecamp3.ch erreichbar sein. 
Grundsätzlich werden wir mit der API den Grundsätzen eines REST-Interfaces folgen. Dabei gibt es für jede Entität eine eigene Route (URL). Weitere Filter werden als GET-Parameter übergeben.

Für die einzelnen Entitäten können die gültigen URL's hier gefunden werden:  
**Wichtig - sämtliche Daten werden entsprechend des authentifizierten Users gefiltert**

## User
### Felder
* entity
* id
* firstname
* surname
* scoutname

### URL
http://api.ecamp3.ch/user/  
Liefert alle (für den authentifizierten User sichtbaren) User

http://api.ecamp3.ch/user/$id$  
Liefert den User mit der ID = $id$


## UserCamp
### Felder
* entity
* id
* user_id
* camp_id
* role
 * leader
 * coach
 * guest
 * ...

### URL
http://api.ecamp3.ch/usercamp/  
Liefert alle Verknüpfungen zwischen User und Lager.

http://api.ecamp3.ch/usercamp/?camp=$id$  
Liefert alle Verknüpfungen vom Lager mit der ID = $id$

http://api.ecamp3.ch/usercamp/?user=$id$  
Liefert alle Verknüpfungen vom User mit der Id = $id$

http://api.ecamp3.ch/usercamp/$id$  
Liefert die User-Lager Verknüpfung mit der ID = $id$


## Camp
### Felder
* entity
* id
* name

### URL
http://api.ecamp3.ch/camp/  
Liefert alle Lager

http://api.ecamp3.ch/camp/?owner=$id$  
Liefert alle Lager, welche dem User mit der ID = $id$ gehören.

http://api.ecamp3.ch/camp/?group=$id$  
Liefert alle Lager, welche der Gruppe mit der ID = $id$ gehören.

http://api.ecamp3.ch/camp/$id$  
Liefert das Lager mit der ID = $id$


## Period
### Felder
* entity
* id
* start_date
* name

### URL
http://api.ecamp3.ch/period/  
Liefert alle Perioden

http://api.ecamp3.ch/period/?camp=$id$  
Liefert alle Perioden vom Lager mit der ID = $id$

http://api.ecamp3.ch/$id$  
Liefert die Periode mit der ID = $id$


## Day
### Felder
* entity
* id
* offset

### URL
http://api.ecamp3.ch/day/  
Liefert alle Tage

http://api.ecamp3.ch/day/?period=$id$  
Liefert alle Tag der Periode mit der ID = $id$

http://api.ecamp3.ch/day/?camp=$id$  
Liefert alle Tag vom Lager mit der ID = $id$

http://api.ecamp3.ch/day/$id$  
Liefert den Tag mit der ID = $id$


## Event
### Felder
* entity
* id
* eventcategory_id
* name

### URL
http://api.ecamp3.ch/event/  
Liefert alle Programmblöcke

http://api.ecamp3.ch/event/?camp=$id$  
Liefert alle Programmblöcke welche zum Lager mit der ID=$id gehören.

http://api.ecamp3.ch/event/$id$  
Liefert den Programmblock mit der ID = $id$.


## Programmblock Planung (Zeit)
### Felder
* entity
* id
* event_id
* period_id
* start
 * Start des Programmblocks, relativ zum Start-Datum der Periode
* end
 * Ende des Programmblocks, relativ zum Start-Datum der Periode

### URL
http://api.ecamp3.ch/eventinstance/  
Liefert die Zeiten aller geplanten Programmblöcke.

http://api.ecamp3.ch/eventinstance/?event=$id$  
Liefert die Zeiten, an welchen der Programmblock mit der ID = $id$ statt findet.

http://api.ecamp3.ch/eventinstance/?camp=$id$  
Liefert die Zeiten aller geplanten Programmblöcke vom Lager mit der ID = $id$

http://api.ecamp3.ch/eventinstance/?period=$id$  
Liefert die Zeiten aller geplanten Programmblöcke der Periode mit der ID = $id$

http://api.ecamp3.ch/eventinstance/?day=$id$  
Liefert die Zeiten aller geplanten Programmblöcke vom Tag mit der ID=$id$

http://api.ecamp3.ch/eventinstance/$id$  
Liefert den Zeitpunkt mit der ID = $id$


## Programmblock Verantwortliche
### Felder
* entity
* id
* event_id
* usercamp_id
* name
* role
 * main
 * helper
 * ...

### URL
http://api.ecamp3.ch/eventresp/  
Liefert alle Verknüpfungen zwischen Block und User, welche dessen Verantwortung für den Block markiert.

http://api.ecamp3.ch/eventresp/?event=$id$  
Liefert Verknüpfungen zu einem User vom Block mit der ID = $id$

http://api.ecamp3.ch/eventresp/?user=$id$  
Liefert Verknüpfungen zu einem Block vom User mit der ID = $id$

http://api.ecamp3.ch/eventresp/$id$  
Liefert die Block-User Verknüpfung mit der ID = $id$


## Programmblock Kategorie
### Felder
* entity
* id
* name
* prefix
* style
 * 1 2 3
 * a b c
 * A B C
 * i ii iii
 * I II III

### URL
http://api.ecamp3.ch/eventcategory/  
Liefert alle Programmblock Kategorien

http://api.ecamp3.ch/eventcategory/?camp=$id$  
Liefert alle Programmblock Kategorien vom Lager mit der ID = $id$

http://api.ecamp3.ch/eventcategory/$id$
Liefert die Programmblock Kategorie mit der ID = $id$.