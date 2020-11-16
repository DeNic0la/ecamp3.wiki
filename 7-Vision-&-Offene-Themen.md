## Print 
- Type
  - HTML --> PDF (Webkit -> [Zend, Nuxt])
  - Immer wenn möglich HTML, da bereits vorhanden
  - Alternativen?
- Was muss es können?
  - Aus Liste von eingeschränkten Bausteinen auswählen
  - Seitenzahlen
  - Verlinkt
  - Picasso muss vernünftig aussehen
  
## Background Jobs
- Erster Wurf in MySql Datenbank
  - Einstiegshürde tief
  - [SLM Queue](https://github.com/JouwWeb/SlmQueue)
  - [Queue Interop](https://github.com/queue-interop/queue-interop)
  - [php-enqueue](https://github.com/php-enqueue/enqueue-dev)

## Richtext / Markdown
- https://tiptap.scrumpy.io/
- http://htmlpurifier.org/docs

## File Share


## Mail
- Öffentliche Dienste
  - Mails sind schwierig, DKIM, Server, Headers
- Via [laminas-mail](https://github.com/laminas/laminas-mail) 
  - TransportProvider der an gewünschter Anbieter funktioniert
- Via [slm-mail](https://github.com/JouwWeb/SlmMail)

## Error Reporting ✅
- [Sentry](https://sentry.io/for/php/)
- [#471](https://github.com/ecamp/ecamp3/issues/471)
- [Whoops](http://filp.github.io/whoops/)

## Guidelines
- @ManuelMeister überprüft Design und markiert Best Practice [#508](https://github.com/ecamp/ecamp3/issues/508)
- File Naming Strategie
  - Namen müssen mind. zweiteilig sein
  - Im View Ordner geht es nach Route
  - Im Components Order sind Components mit Entitätsbezug so abgelegt
  - Ab 7 Components werden Unterordner erstellt
  - Wer dies umsetzt hat das Recht den Feinschliff zu machen

## i18n ✅
- Ungewissenheit, was der Key genau bedeutet, wird durch ein IDE Plugin gelöst
- Strukturierung

```json
{
  "global": {},
  "entity": {
    "camp": {
      "name": "Lager",
      "fields": {
        "motto": "Motto",
        "title": "Titel"
      },
      "validation": {
        "Custom"
      },
    },
  },
  "components": {
    "gemäss Pfad"
  },
  "views": {
    "gemäss Pfad"
  },
  "activityContent": {
    "xyz": {
      "components": {},
      "entity": {},
      "views": {}
    }
  }
}
```