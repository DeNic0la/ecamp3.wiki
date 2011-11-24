Die Projekt Architektur von eCamp3 ist festgelegt und in 3 Layer unterteilt.

![eCamp Projekt Architektur](http://yuml.me/3880eefa)

[Edit UML](http://yuml.me/edit/3880eefa)

### Module:

Beispiele dafür sind WebApp, MobileApp oder WebApi.
Module sind die Interfaces gegenüber dem Benutzer. Sie stellen HTML, JS und CSS zur verfügung. 
Eingaben und Absichten werden in die "CoreApi-Sprache" übersetzt.

[Weitere Details](https://github.com/ecamp/ecamp3/wiki/Projekt-Architektur---Module)


### CoreApi:

Die CoreApi ist eine API für den Kern von eCamp3. Module dürfen nicht direkt auf den Kern zugreifen. Ausschliesslich funktionalität, welche von der CoreApi bereit gestellt wird, kann verwendet werden!

[Weitere Details](https://github.com/ecamp/ecamp3/wiki/Project-Architektur---CoreApi)


### Core:

Der Kern von eCamp. Er beinhaltet die Logik, sichert die Konsistenz und üebrprüft Berechtigungen.

[Weitere Details](https://github.com/ecamp/ecamp3/wiki/Projekt-Architektur---Core)