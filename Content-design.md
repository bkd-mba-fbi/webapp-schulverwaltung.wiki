Das Modul besteht aus 4 Arbeitsgebieten:
* [Präsenzkontrolle](https://github.com/erz-mba-fbi/absenzenmanagement/wiki/Content-design#präsenzkontrolle)
* [Offene Absenzen](https://github.com/erz-mba-fbi/absenzenmanagement/wiki/Content-design#offene-absenzen)
* [Absenzen bearbeiten (suchen, erfassen, löschen)](https://github.com/erz-mba-fbi/absenzenmanagement/wiki/Content-design#absenzen-bearbeiten-suchen-erfassen-löschen)
* [Auswertung](https://github.com/erz-mba-fbi/absenzenmanagement/wiki/Content-design#auswertung)
***
## Präsenzkontrolle
* Endpunkte
  * `GET /LessonPresences/Today`
  * `GET /PresenceTypes`
  * `GET /Students`, `/Students/{{id}}/LegalRepresentatives`, `/Students/{{id}}/ApprenticeshipContract/Current`
* X-Role-Restriction: `LessonTeacherRole` -> Fachlehrkräfte, die als Ressource erfasst sind und mind. eine Lektionsbelegung haben
* Scrollposition wird wiederhergestellt beim Wechsel vom Profil und Kommentar auf die Liste

### Switcher
* Anzeige der aktuellen bzw. der nächsten Lektion des heutigen Tages. Wird die Seite neu geladen, wird die aktuelle Lektion gemäss Uhrzeit aktualisiert. Findet heute keine Lektion statt, erscheint ein entsprechender Text.
* Wenn keine vorherige bzw. nächste Lektion vorhanden ist, erscheint eine entsprechende Notifikation und der/die Pfeile sind disabled
* Kalender: Datepicker in der Browsersprache, Anzeige der ersten Lektion des gewählten Tages (ausser bei heute)
* `LessonPresences.EventDesignation` Name der Lektion
* `LessonPresences.LessonDateTimeFrom` Datum der Lektion (Datumteil)
* `LessonPresences.LessonDateTimeFrom` `LessonPresences.LessonDateTimeTo` Zeit (von/bis) der Lektion ISO 8601 lokale Zeit (Zeitteil)
* Laden der LessonPresences eines beliebigen Tags über Filter `/LessonPresences?filter.LessonDateTimeFrom==2019-10-14`

### Weitere Elemente
* Spinner nur beim Wechsel auf anderen Kalendertag (nicht beim Laden der aktuellen Lektion)
* Fotoansicht (Default beim Laden) und Listenansicht
  * Fotos rechteckig 4:3
  * falls kein Foto: 404 und Anzeige eines Platzhalters
  * Anordnung der Kacheln von links nach rechts und von oben nach unten (Listenansicht: 1 Zeile pro Person)
* Suche: Filter, der die Liste der Lernenden nach "Nachname" und "Vorname" filtert, keine Limitierung auf Anzahl Buchstaben bei Eingabe

### Liste der Lernenden
* `LessonPresences.StudentFullName` Nachname Vornamen; Sortierung A-Z
* `LessonPresences` beinhalten alle Lernenden, unabhängig vom Status (Hinweis: Einschränkung auf Lektionen von Anmeldungen mit OK-Status)
* Gruppierung der Liste nach `LessonRef.Id`

### Lektionen
* Blocklektionen: gleicher Anlass === `LessonPresences.EventRef.Id`; nicht für Kommentarerfassung
* `LessonPresences.WasAbsentInPrecedingLesson` in Vorlektion abwesend, nur für `/LessonPresences/Today`

### Präsenzstatus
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

### Kommentar
* `LessonPresences.Comment` wird angezeigt bei folgenden Einträgen:
  * Abwesend
  * Verspätung
  * Anwesend und/oder `PresenceType.IsComment=1`
* Eingabe von max. 255 Zeichen
* Darstellung einzeilig und ellipsiert (...)

### Lernenden-Profil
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
## Offene Absenzen
* Endpunkte
    * `GET /LessonPresences/?
filter.TypeRef==11&filter.ConfirmationStateId==219&filter.HasStudyCourseConfirmationCode==false/false`
    * `GET /DropDownItems/AbsenceConfirmationStates`
    * `GET /PresenceTypes/`
* X-Role-Restriction:
  * `LessonTeacherRole` wenn `HasStudyCourceConfirmationCode==false` -> Fachlehrkräfte, die als Ressource erfasst sind
  * `ClassTeacherRole` wenn `HasStudyCourceConfirmationCode==true` -> Klassenlehrkräfte, die als Ressource erfasst sind
* Scrollposition wird wiederhergestellt beim Wechsel vom Detail und von Bearbeiten auf die Liste sowie beim Wechsel vom Bearbeiten auf das Detail

### Liste
* Sind keine Einträge vorhanden, wird ein entsprechender Text angezeigt
* Suche: Filter, der die Liste der Lernenden nach "Nachname" und "Vorname" filtert, keine Limitierung auf Anzahl Buchstaben bei Eingabe
* Sortierung
  * `Sort1` nach Name (A-Z), `Sort2` nach Datum (älteste Absenz zuerst) (Default)
  * `Sort1` nach Name (Z-A), `Sort2` nach Datum (älteste Absenz zuerst)
  * `Sort1` nach Name (A-Z), `Sort2` nach Datum (neuste Absenz zuerst)
* Pro Lernende und Tag wird 1 Eintrag angezeigt
* Sobald mind. 1 Absenz ausgewählt wurde, kann die Aktion "Bearbeiten erfolgen"
* Bei Klick auf "Bearbeiten" (Icon Bleistift) kommt der Dialog zur Bestätigung der Absenz
* Bei Klick auf den Namen kommt der Detail-Dialog zu den abwesenden Lektionen

### Detail
* Detail der Lektion(en) wird angezeigt: 
* Vorhandener Kommentar wird angezeigt
* Sobald mind. 1 Eintrag ausgewählt wurde, kann die Aktion "Bearbeiten" erfolgen
* Über die Checkbox "Alle" können alle Einträge zusammen ausgewählt werden

### Bearbeiten
* Auswahl entschuldigt oder unentschuldigt
* `ConfirmationValue` Id des `AbsenceConfirmationState` aus Dropdown bei "entschuldigt", `null` bei "unentschuldigt"
* Dropdown:
  * Sortierung nach `Sort`
  * `/PresenceTypes/?filter.NeedsConfirmation==true&filter.IsAbsence==true&filter.Active==true`
* Der Kommentar wird nicht mitgegeben, damit er nicht überschrieben wird

## Absenzen bearbeiten (suchen, erfassen, löschen)
* Endpunkte
  * `GET /PresenceTypes/`
  * `GET /DropDownItems/AbsenceConfirmationStates`
  * `GET /Students`
  * `GET /LessonPresences/`
* Zugriff:
  * Fachlehrkraft: alle Lernenden der eigenen Lektionen
  * Klassenlehrkraft: alle Lektionen der Lernenden der eigenen Klasse(n)
  * Absenzen-Administrator/in: alle Lektionen aller Lernenden

### Suchkriterien
* Mind. 1 Feld muss einen Wert haben, damit die Suche durchgeführt werden kann 
* Die Felder sind "Typeahead-Felder" und werden lazy geladen, wenn ein Suchterm eingegeben wird; Suche ab 3 Zeichen
* Kriterien mit Dropdowns:
  * Name `GET /Students?filter.FullName=~*john*`
  * Fach `GET /ModuleInstances?filter.Designation=~*math*`
  * Klasse `GET /StudyClasses?filter.Number=~*DHF2018a*`
  * Datum von
  * Datum bis
  * Weitere Kriterien
    * Grund `GET /PresenceTypes?filter.IsComment==false&filter.Active==true`, Sortierung nach `Sort`
    * Status `GET /DropDownItems/AbsenceConfirmation`, Sortierung nach `Value`

### Tabelle
* Die Tabelle wird erst angezeigt, wenn die Suche durchgeführt wurde und Resultate gefunden wurden; gibt es keine Resultate wird stattdessen ein entsprechender Text angezeigt
* Sobald mind. 1 Eintrag ausgewählt wurde, kann die Aktion "Bearbeiten" erfolgen
* Über die Checkbox "Alle" können alle Einträge zusammen ausgewählt werden
* Bei Klick auf "Bearbeiten" (Icon Bleistift) kommt der Dialog zur Bearbeitung der Präsenzinformation
* Spalten:
  * Präsenz: siehe [Präsenzkontrolle - Präsenzstatus](https://github.com/erz-mba-fbi/absenzenmanagement/wiki/Content-design#präsenzstatus)
  * `StudentFullName`; `EventDesignation`, `StudyClassNumber` Name; Fach, Klasse
  * `LessonDateTimeFrom` - `LessonDateTimeTo` Zeit (Teil)
  * `ConfirmationStateId` -> `DropDownItems/AbsenceConfirmationStates.Value` Status
  * `TypeRef` -> `PresenceTypes.Designation`; `Comment` Grund; Kommentar
  * `LessonDateTimeFrom` - `LessonDateTimeTo` Datum (Teil)
  * `TeacherInformation` Lehrkraft
* Paginierung
  * Defaultwert für `limit` in `settings.js`
  * Beim Herunterscrollen zum Seitenende wird automatisch die nächste Page geladen
  * Spinner angezeigt
  * Als Anzahl "x Resultate" wird das X-Pagination-Total angezeigt (damit man sieht, dass beim "Alle Auswählen" nur die sichtbaren Einträge ausgewählt werden)
  * Responses, welche eingeschränkt wurden, enthalten folgende Header:
    * `X-Pagination-Offset` Offset welcher für die Anfrage angewandt wurde
    * `X-Pagination-Limit` Limit welches für die Anfrage angewandt wurde. Das Limit spiegelt nicht zwingend die Anzahl Einträge in der Response wieder, sonder lediglich die angefragte Einschränkung. Es ist also möglich dass Offset + Limit das Total übersteigt.
    * `X-Pagination-Total` Totale Anzahl Einträge welche auf dem Server vorhanden sind. Dieser Response Header wird nur angegeben wenn im Request Header X-Pagination-Total: on übergeben wird.

### Bearbeiten
* Absenz Dropdown
    * Sortierung nach `Sort`
    * Dropdown `/PresenceTypes/?filter.NeedsConfirmation==true&filter.IsAbsence==true&filter.Active==true`
      oder [#26](https://github.com/erz-mba-fbi/absenzenmanagement/issues/26) `NeedsConfirmation==true && Id!==settings.absencePresenceTypeId && Active==true`

**Bulk requests**
* Absenz:
  * entschuldigt: `/LessonPresences/Edit` mit `PresenceTypeId: Id des ausgewählten PresenceType im Dropdown`, `ConfirmationValue: settings.excusedAbsenceStateID`
  * unentschuldigt: `/LessonPresences/Edit` mit `PresenceTypeId: settings.absencePresenceType`, `ConfirmationValue: settings.unexcusedAbsenceStateID`
  * zu bestätigen: `/LessonPresences/Edit` mit `PresenceTypeId: settings.absencePresenceType`, `ConfirmationValue: settings.unconfirmedAbsenceStateID`
* Dispensation: `/LessonPresences/Edit` mit `PresenceTypeId: settings.dispensationPresenceTypeID`, `ConfirmationValue: null`
* Freier Halbtag: `/LessonPresences/Edit` mit `PresenceTypeId: settings.halfdayPresenceTypeID`, `ConfirmationValue: null`
* Verspätung: `/LessonPresences/Edit` mit `PresenceTypeId: settings.latePresenceTypeID`, `ConfirmationValue: null`
* Anwesend: `LessonPresences/Reset` mit `WithComment: false`
* Kommentare werden nicht angezeigt, werden aber bei Statuswechseln mitgenommen

***
## Auswertung
* Endpunkte
  * `GET /Students`
  * `GET /LessonPresences/Statistics`
* Zugriff:
  * Fachlehrkraft: alle Lernenden der eigenen Lektionen
  * Klassenlehrkraft: alle Lektionen der Lernenden der eigenen Klasse(n)
  * Absenzen-Administrator/in: alle Lektionen aller Lernenden

### Suchkriterien
* Mind. 1 Feld muss einen Wert haben, damit die Suche durchgeführt werden kann 
* Die Felder sind "Typeahead-Felder" und werden lazy geladen, wenn ein Suchterm eingegeben wird; Suche ab 3 Zeichen
* Kriterien mit Dropdowns:
  * Name `GET /Students?filter.FullName=~*john*`
  * Fach `GET /ModuleInstances?filter.Designation=~*math*`
  * Klasse `GET /StudyClasses?filter.Number=~*DHF2018a*`

### Tabelle
* Die Tabelle wird erst angezeigt, wenn die Suche durchgeführt wurde und Resultate gefunden wurden; gibt es keine Resultate wird stattdessen ein entsprechender Text angezeigt
* Sobald mind. 1 Eintrag ausgewählt wurde, kann die Aktion "Bearbeiten" erfolgen
* Spalten:
  * `StudentFullName` Name
  * `TotalAbsences` Total
  * `TotalAbsencesValidExcuse` Entschuldigt
  * `TotalAbsencesWithoutExcuse` Unentschuldigt
  * `TotalAbsencesUnconfirmed` Offen
  * `TotalIncidents` Verspätung
  * `TotalHalfDays` Halbtage
* Paginierung: siehe [Absenzen bearbeiten - Tabelle](https://github.com/erz-mba-fbi/absenzenmanagement/wiki/Content-design#tabelle)