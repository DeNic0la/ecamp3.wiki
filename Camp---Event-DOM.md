# Camp / Event DOM

![Camp / Event DOM](http://yuml.me/26783677)

[(Edit DOM)](http://yuml.me/edit/26783677)

## Camp:
Eine Camp-Entität repräsentiert ein Lager. Ein Lager besteht aus einer Liste von Subcamps (TeilLager). Weiter sind alle Events, welche zu diesem Lager gehören direkt vom Lager referenziert. Zudem sind weitere Angaben denkbar (ein Beispiel ist die GeoPosition)

## Subcamp:
Ein Subcamp ist ein Teil eines Lagers. Jedes Subcamp definiert, an welchem Tag es beginnt und wie lange es dauert. Ein solches Subcamp kann mehrfach instanziiert werden (SubcampInstance). Ein mehrfaches instanziieren eines solchen Subcamps ermöglicht es, parallele Programme zu entwickeln.

**Ein Beispiel:**

Eine Pfadiabteilung geht die ersten Woche gemeinsam ins SoLa, in der zweiten Woche teilen sich die Mädels und Jugns auf zwei Lager auf. Dies kann nun realisiert werden, indem die erste Woche ein Subcamp mit einer Instance und die zweite Woche ein Subcamp mit zwei Instancen realisiert wird.

## SubcampInstance:
(Siehe Subcamp)

Die SubcampInstance führt Felder für die Geschichte des Teillagers.

## Day:
Die Entität Day speichert die Tagesgeschichte und den Offset an Tagen, seit begin des Subcamps.
Day kann weiter verwendet werden, um einen Tag zu referenzieren (z.B. für einen Tageschef).

## Event:
Ein Event hält alle Informationen von einem Block im Lager, ausser wann dieser statt findet. 

## EventInstance:
Eine EventInstance legt fest, wann ein Event statt findet. Es wird die SubcampInstance und die verstrichene Zeit seit Begin des Subcamps als relativen Bezug verwendet. Zudem legt die EventInstance fest, wie lange der Block dauert.
