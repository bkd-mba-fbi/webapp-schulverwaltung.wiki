Das Modul besteht aus 4 Arbeitsgebieten:
* [Präsenzkontrolle](https://github.com/erz-mba-fbi/absenzenmanagement/wiki/Content-design#präsenzkontrolle)
* [Offene Absenzen](https://github.com/erz-mba-fbi/absenzenmanagement/wiki/Content-design#offene-absenzen)
* [Absenzen bearbeiten (suchen, erfassen, löschen)](https://github.com/erz-mba-fbi/absenzenmanagement/wiki/Content-design#absenzen-bearbeiten-suchen-erfassen-löschen)
* [Auswertung](https://github.com/erz-mba-fbi/absenzenmanagement/wiki/Content-design#auswertung)
***
### Präsenzkontrolle
* Endpunkte
  * `GET /LessonPresences/Today`
  * `GET /PresenceTypes`
  * `GET /Students`, `/Students/{{id}}/LegalRepresentatives`, `/Students/{{id}}/ApprenticeshipContract/Current`
* X-Role-Restriction: `LessonTeacherRole` -> Fachlehrkräfte, die als Ressource erfasst sind und mind. eine Lektionsbelegung haben
* Scrollposition wird wiederhergestellt beim Wechsel vom Profil und Kommentar auf die Liste

**Switcher**
* Anzeige der aktuellen bzw. der nächsten Lektion des heutigen Tages. Wird die Seite neu geladen, wird die aktuelle Lektion gemäss Uhrzeit aktualisiert. Findet heute keine Lektion statt, erscheint ein entsprechender Text.
* Wenn keine vorherige bzw. nächste Lektion vorhanden ist, erscheint eine entsprechende Notifikation und der/die Pfeile sind disabled
* Kalender: Datepicker in der Browsersprache, Anzeige der ersten Lektion des gewählten Tages (ausser bei heute)
* `LessonPresences.EventDesignation` Name der Lektion
* `LessonPresences.LessonDateTimeFrom` Datum der Lektion (Datumteil)
* `LessonPresences.LessonDateTimeFrom` `LessonPresences.LessonDateTimeTo` Zeit (von/bis) der Lektion ISO 8601 lokale Zeit (Zeitteil)
* Laden der LessonPresences eines beliebigen Tags über Filter `/LessonPresences?filter.LessonDateTimeFrom==2019-10-14`

**Weitere Elemente**
* Spinner nur beim Wechsel auf anderen Kalendertag (nicht beim Laden der aktuellen Lektion)
* Fotoansicht (Default beim Laden) und Listenansicht
  * Fotos rechteckig 4:3
  * falls kein Foto: 404 und Anzeige eines Platzhalters
  * Anordnung der Kacheln von links nach rechts und von oben nach unten (Listenansicht: 1 Zeile pro Person)
* Suche: Filter, der die Liste der Lernenden nach "Nachname" und "Vorname" filtert, keine Limitierung auf Anzahl Buchstaben bei Eingabe

**Liste der Lernenden**
* `LessonPresences.StudentFullName` Nachname Vornamen; Sortierung A-Z
* `LessonPresences` beinhalten alle Lernenden, unabhängig vom Status -> Einschränkung der View `qryBrn_Bus_Praesenzinformation` auf Lektionen von Anmeldungen mit OK-Status
* Gruppierung der Liste nach `LessonRef.Id`

**Lektionen**
* Blocklektionen: gleicher Anlass === `LessonPresences.EventRef.Id`; nicht für Kommentarerfassung
* `LessonPresences.WasAbsentInPrecedingLesson` in Vorlektion abwesend, nur für `/LessonPresences/Today`

**Präsenzstatus**
* `LessonPresence.PresenceTypeRef.Id == PresenceTypes.Id &&` Mapping zum Status
* `PresenceTypes.Designation` Statusname; wird angezeigt, wenn Statuswechsel nicht möglich (`PresenceTypes.IsDispensation=1`, `PresenceTypes.IsHalfDay=1` oder mit Grund entschuldigte `PresenceTypes.IsAbsence=1`)
* Abwesend (rot): `PresenceTypes.isAbsence=1 || PresenceTypes.IsDispensation=1 || PresenceTypes.IsHalfDay=1`
* Verspätung (orange): `PresenceTypes.IsIncident=1 && PresenceTypes.Id=<Id des PresenceTypes Verspätung aus settings.js>`
* Anwesend (grün): alle anderen PresenceTypes oder kein PresenceTypes
* Präsenzstatuswechsel: Anwesend -> Abwesend -> Verspätung -> Anwesend etc.
  * Anwesend: Statuswechsel erlaubt -> `LessonPresences.TypeRef.Id === null && LessonPresences.ConfirmationStateId === null || PresenceTypes.IsComment`
  * Abwesend: Statuswechsel erlaubt -> `LessonPresences.TypeRef.Id === 11 && LessonPresences.ConfirmationStateId === 219`
  * Verspätung: Statuswechsel erlaubt -> `LessonPresences.TypeRef.Id === 20`
  * Andere: Statuswechsel NICHT erlaubt -> `PresenceTypes.Designation` und entsprechende Notifikation anzeigen
  * Workaround null value set ConfirmationValue [#77](https://github.com/erz-mba-fbi/absenzenmanagement/issues/77)
    * Anwesend auf Abwesend PUT /LessonPresences/Edit Body `{"LessonIds":[ids],"PersonIds":[ids],"PresenceTypeId":settings.absencePresenceTypeId, ConfirmationValue":settings.unconfirmedAbsenceStateId}`
    * Abwesend auf Verspätet PUT /LessonPresences/Edit Body `{"LessonIds":[ids],"PersonIds":[ids],"PresenceTypeId":settings.latePresenceTypeId}`
    * Verspätet auf Anwesend PUT /LessonPresences/Reset Body `{"LessonIds":[ids],"PersonIds":[ids]}`
  * Think Time 3 Sekunden (via Debouncing [#10](https://github.com/erz-mba-fbi/absenzenmanagement/issues/10)?)
  * evtl. Ergänzungen aus [#49](https://github.com/erz-mba-fbi/absenzenmanagement/issues/49)

**Kommentar**
* `LessonPresences.Comment` wird angezeigt bei folgenden Einträgen:
  * Abwesend
  * Verspätung
  * Anwesend und/oder `PresenceType.IsComment=1`
* Eingabe von max. 255 Zeichen
* Darstellung einzeilig und ellipsiert (...)

**Lernenden-Profil**
* `/Students` bei Klick auf Foto oder Namen
  * `Students.FullName` Nachname Vornamen
  * `Students.Birthdate` Geburtsdatum
  * `Students.Gender` Geschlecht
  * `Students.AddressLine1`, `Students.AddressLine2`, `Students.PostalCode`, `Students.Location` Adresse
  * `Students.PhonePrivate`, `Students.PhoneMobile` Telefon
  * `Students.DisplayEmail` E-Mail
* Gesetzliche Vertretung 1 & 2: `/Students/{{id}}/LegalRepresentatives`: Liste; falls kein GV: leere Liste
  * IN Request auf `/Persons`
  * `Persons.LastName` `Persons.FirstName` Name
  * `Persons.AddressLine1`, `Persons.AddressLine2`, `Persons.Zip`, `Persons.Location` Adresse
  * `Persons.PhonePrivate`, `Persons.PhoneMobile` Telefon
  * `Persons.DisplayEmail` E-Mail
* Lehrbetrieb: `/Students/{{id}}/ApprenticeshipContract/Current`: Liste; falls kein aktueller Lehrvertrag: 404
  * `Persons.CorrespondenceAdress` Adresse von `ApprenticeshipContracts.ApprenticeshipManagerId` (Zeilenumbrüche dargestellt)
  * `Persons.BusinessPhone` Telefon Geschäft von `ApprenticeshipContract.ApprenticeshipManagerId`
  * `Persons.DisplayEmail` E-Mail von `ApprenticeshipContract.ApprenticeshipManagerId`
  * Lehrzeit: `ApprenticeshipContracts.ContractDateFrom`, `ApprenticeshipContracts.ContractDateTo`
  * Berufsbildner/in: `ApprenticeshipContracts.JobTrainerRef.Id`
    * `Persons.LastName` `Persons.FirstName` Name
    * `Persons.PhoneBusiness`, `Persons.PhoneMobile` Telefon
    * `Persons.DisplayEmail` E-Mail
***
### Offene Absenzen
* Endpunkte
  * `GET /LessonPresences/?filter.TypeRef==11&ConfirmationStateId==219&filter.HasStudyCourceConfirmationCode==true/false`
* X-Role-Restriction:
  * `LessonTeacherRole` wenn `HasStudyCourceConfirmationCode==false`
  * `ClassTeacherRole` wenn `HasStudyCourceConfirmationCode==true`
* Zugriff: Fach- oder Klassenlehrkräfte, die als Ressource erfasst sind und mind. eine Lektionsbelegung haben.
* Anlass-Code "STG: Bestätigung der Absenzen durch Klassenlehrkraft"
* Scrollposition wird wiederhergestellt beim Wechsel vom Detail und von Bearbeiten auf die Liste sowie beim Wechsel vom Bearbeiten auf das Detail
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