## Idee:
Es sollen ToDo-Liste für Blöcke, wie auch für das Lager geführt werden können. Dabei besteht eine ToDo Liste aus einer Bezeichnung und dessen Einträge.

Jeder Eintrag einer ToDo-Liste hat eine Deadline, einen Title, eine Beschreibung und ein Flag, ob das Todo erledigt ist. Zudem kann jedes ToDo einer Person (einem Contributor) zugeordnet werden.

## Datenmodell:
**TodoList**
* title

**TodoItem**
* title
* description
* deadline
* done
* responsible (Contributor)

**CampTodoList**
* camp
* todoList

## UML:
![UML](http://yuml.me/2f86e004.svg)