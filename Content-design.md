Das Modul besteht aus 4 Arbeitsgebieten:
* Präsenzkontrolle
* Offene Absenzen
* Absenzen bearbeiten (suchen, erfassen, löschen)
* Auswertung
***
### Präsenzkontrolle
* Endpunkte
  * `GET /LessonPresences/Today`
  * `GET /PresenceTypes`
  * `GET /Students`, `/Students/{{id}}/LegalRepresentatives`, `/Students/{{id}}/ApprenticeshipContract/Current`
* X-Role-Restriction: `LessonTeacherRole` -> Fachlehrkräfte, die als Ressource erfasst sind und mind. eine Lektionsbelegung haben
* Anzeige der aktuellen bzw. der nächsten Lektion des heutigen Tages. Wird die Seite neu geladen, wird die aktuelle Lektion gemäss Uhrzeit aktualisiert. Findet heute keine Lektion statt, erscheint ein entsprechender Text.
* Erste/letzte Lektion des Tages: Bei Klick auf die vorherige/nächste Lektion erscheint eine Notifikation: "Es ist keine vorherige bzw. nachfolgende Lektionen am gewählten Tag vorhanden, bitte benutzen Sie den Kalender"
* Spinner nur beim Wechsel auf einen anderen Kalendertag (nicht beim Laden der aktuellen Lektion)
* Kalender
  * Datepicker in der Browsersprache
  * Anzeige der ersten Lektion des gewählten Tages (ausser bei heute)
* Fotoansicht (Default beim Laden) und Listenansicht
  * Fotos rechteckig 4:3
  * falls kein Foto: 404 und Anzeige eines Platzhalters
  * Anordnung der Kacheln von links nach rechts und von oben nach unten (Listenansicht: 1 Zeile pro Lernende)
* Lernende: Anzeige `StudentFullName`, Sort1 nach Nachname und Sort2 nach Vorname (A-Z)
* Suche: Filter, der die Liste der Lernenden nach "Nachname" und "Vorname" filtert, keine Limitierung auf Anzahl Buchstaben bei Eingabe
* Lernenden-Profil:
  * `/Students` bei Klick auf Foto oder Namen
  * `/Students/{{id}}/LegalRepresentatives`: Liste; falls kein GV: leere Liste
  * `/Students/{{id}}/ApprenticeshipContract/Current`: Liste; falls kein aktueller LV: 404
* Kommentar:
  * einzeilig und ellipsiert (...)
  * Eingabe von max. 255 Zeichen
  * Änderung:
* Blocklektionen: gleicher Anlass === `LessonPresences.EventRef.Id`; nicht für Kommentarerfassung
* In Vorlektion abwesend: `LessonPresences.WasAbsentInPrecedingLesson`, nur für `/LessonPresences/Today`

**Präsenzstatus**



* Think Time 3 Sekunden: Verzögerung beim Wechsel des Präsenzstatus (via Debouncing [#10](https://github.com/erz-mba-fbi/absenzenmanagement/issues/10)?)


***
### Offene Absenzen
* Endpunkte
  * `GET /LessonPresences/?filter.TypeRef==11&ConfirmationStateId==219&filter.HasStudyCourceConfirmationCode==true/false`
* X-Role-Restriction:
  * `LessonTeacherRole` wenn `HasStudyCourceConfirmationCode==false`
  * `ClassTeacherRole` wenn `HasStudyCourceConfirmationCode==true`
* Zugriff: Fach- oder Klassenlehrkräfte, die als Ressource erfasst sind und mind. eine Lektionsbelegung haben.
* Anlass-Code "STG: Bestätigung der Absenzen durch Klassenlehrkraft"
* Sortierung
  * Sort1 nach Name (A-Z), Sort2 nach Datum (älteste Absenz zuerst) (Default)
  * Sort1 nach Name (Z-A), Sort2 nach Datum (älteste Absenz zuerst)
  * Sort1 nach Name (A-Z), Sort2 nach Datum (neuste Absenz zuerst)
* Pro Lernende und Tag wird 1 Eintrag angezeigt

***
### Absenzen bearbeiten (suchen, erfassen, löschen)
* Zugriff:
  * Fachlehrkraft: alle Lernenden der eigenen Lektionen
  * Klassenlehrkraft: alle Lektionen der Lernenden der eigenen Klasse(n)
  * Absenzen-Administrator/in: alle Lektionen aller Lernenden
***
### Auswertung
* Zugriff:
  * Fachlehrkraft: alle Lernenden der eigenen Lektionen
  * Klassenlehrkraft: alle Lektionen der Lernenden der eigenen Klasse(n)
  * Absenzen-Administrator/in: alle Lektionen aller Lernenden