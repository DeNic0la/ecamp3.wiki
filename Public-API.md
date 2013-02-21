In einem erster Schritt werden wir eine API zur Verfügung stellen, welche ausschliesslich zum lesen von Daten dienen wird. Erweiterungen sind natürlich denkbar, geniessen jedoch im Moment nicht die entsprechende Priorität.

Die API wird grundsätzlich unter der URL http://api.ecamp3.ch erreichbar sein. 
Grundsätzlich werden wir mit der API den Grundsätzen eines REST-Interfaces folgen. Dabei gibt es für jede Entität eine eigene Route (URL). Weitere Filter werden als GET-Parameter übergeben.

Für die einzelnen Entitäten können die gültigen URL's hier gefunden werden:  
**Wichtig - sämtliche Daten werden entsprechend des authentifizierten Users gefiltert**

## User
http://api.ecamp3.ch/user/  
Liefert alle (für den authentifizierten User sichtbaren) User

http://api.ecamp3.ch/user/$id$  
Liefert den User mit der ID = $id$


## UserCamp
http://api.ecamp3.ch/usercamp/  
Liefert alle Verknüpfungen zwischen User und Lager.

http://api.ecamp3.ch/usercamp/?camp=$id$  
Liefert alle Verknüpfungen vom Lager mit der ID = $id$

http://api.ecamp3.ch/usercamp/?user=$id$  
Liefert alle Verknüpfungen vom User mit der Id = $id$

http://api.ecamp3.ch/usercamp/$id$  
Liefert die Verknüpfung mit der ID = $id$


## Camp
http://api.ecamp3.ch/camp/  
Liefert alle Lager

http://api.ecamp3.ch/camp/?owner=$id$  
Liefert alle Lager, welche dem User mit der ID = $id$ gehören.

http://api.ecamp3.ch/camp/?group=$id$  
Liefert alle Lager, welche der Gruppe mit der ID = $id$ gehören.

http://api.ecamp3.ch/camp/$id$  
Liefert das Lager mit der ID = $id$


## Period
http://api.ecamp3.ch/period/  
Liefert alle Perioden

http://api.ecamp3.ch/period/?camp=$id$  
Liefert alle Perioden vom Lager mit der ID = $id$

http://api.ecamp3.ch/$id$  
Liefert die Periode mit der ID = $id$


## Day
http://api.ecamp3.ch/day/  
Liefert alle Tage

http://api.ecamp3.ch/day/?period=$id$  
Liefert alle Tag der Periode mit der ID = $id$

http://api.ecamp3.ch/day/?camp=$id$  
Liefert alle Tag vom Lager mit der ID = $id$

http://api.ecamp3.ch/day/$id$  
Liefert den Tag mit der ID = $id$


