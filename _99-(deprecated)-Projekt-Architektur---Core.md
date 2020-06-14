# Core

### Der Core nimmt folgende Aufgaben wahr:

* Garantiert Zugang zur Datenbank (mittels Doctrine2 als ORM)
* Garantiert die Konsistenz der Datenbank
* Garantiert Authentifizierung von Benutzer
* Überprüft die Berechtigungen von Benutzer


### Folgender Code gehört in den Kern:

* Entitäten (im Namespace **\Core\Entity**)
* Repositories (im Namespace **\Core\Repository**)
* Event-Plugins (im Namespace **\Core\Plugin**)
* Authentification