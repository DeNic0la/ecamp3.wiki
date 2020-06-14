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

## Error Reporting
- [Sentry](https://sentry.io/for/php/)
- [#471](https://github.com/ecamp/ecamp3/issues/471)

## Style Guidelines
## i18n