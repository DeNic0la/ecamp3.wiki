Die Projekt Architektur von eCamp3 ist festgelegt und in 3 Layer unterteilt.

![eCamp Projekt Architektur](http://yuml.me/3880eefa)


## Module:

Beispiele dafür sind WebApp, MobileApp oder WebApi.



## CoreApi

Die CoreApi ist eine API für den Kern von eCamp3. Module dürfen nicht direkt auf den Kern zugreifen. Ausschliesslich funktionalität, welche von der CoreApi bereit gestellt wird, kann verwendet werden!


## Core

Der Kern von eCamp. Er beinhaltet die Logik, sichert die Konsistenz und üebrprüft Berechtigungen.