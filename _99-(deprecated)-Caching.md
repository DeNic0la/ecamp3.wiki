##eTag

Die REST-API kennt zwei verschiedene Typen von Resourcen:

1. Objekte
2. Listen

###Objekte:
eTag für Caching wird aus den folgenden Details erzeugt:
* Objekt-ID
* ModifyTime vom Objekt
* ID vom authentifizierten User

_Im Falle von Sub-Objekten in der Antwort, muss die ModifyTime vom jünger modifizierten Objekt verwendet werden_

###Listen:
eTag für Caching wird aus den folgenden Details erzeugt:
* ServerResponse

(Alternativ muss die ModifyTime der Liste geführt werden)