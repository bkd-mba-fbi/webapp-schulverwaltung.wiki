Das Modul besteht aus folgenden Arbeitsgebieten:

Lehrpersonen
* [Präsenzkontrolle](https://github.com/bkd-mba-fbi/webapp-schulverwaltung/wiki/Content-design#präsenzkontrolle)
* [Offene Absenzen](https://github.com/bkd-mba-fbi/webapp-schulverwaltung/wiki/Content-design#offene-absenzen)
* [Absenzen bearbeiten (suchen, erfassen, löschen)](https://github.com/bkd-mba-fbi/webapp-schulverwaltung/wiki/Content-design#absenzen-bearbeiten-suchen-erfassen-löschen)
* [Auswertung](https://github.com/bkd-mba-fbi/webapp-schulverwaltung/wiki/Content-design#auswertung)
* [Liste der Anlässe](https://github.com/bkd-mba-fbi/webapp-schulverwaltung/wiki/Content-design#liste-der-anlässe)
* Tests

Lernende:
* [Meine Absenzen](https://github.com/bkd-mba-fbi/webapp-schulverwaltung/wiki/Content-design#meine-absenzen)

Alle:
* [Mein Profil](https://github.com/bkd-mba-fbi/webapp-schulverwaltung/wiki/Content-design#mein-profil)
* [Einstellungen](https://github.com/bkd-mba-fbi/webapp-schulverwaltung/wiki/Content-design#einstellungen)

***
## Allgemein
Damit im Stellvertretungsmodus mittels `X-Role-Restriction` die korrekten Rollen übergeben werden, wird geprüft, ob im Token die Eigenschaft `holder_roles` vorhanden ist. Falls ja, wird die Eigenschaft `roles` mit `holder_roles` überschrieben, sonst wird `roles` benutzt.

## Präsenzkontrolle
* Endpunkte
  * Ausgewähltes Datum: GET `/LessonPresences?filter.LessonDateTimeFrom==2019-10-14`
  * GET `/PresenceTypes`
  * GET `/DropDownItems/AbsenceConfirmationStates`
  * GET `/Persons/me`
  * GET `/LessonTeachers/except/{TeacherTokenIdPerson}/LessonAbsences?expand=LessonRef&filter.Student=;{id};{id}`
  * GET `/Students`, `/Students/{{id}}/LegalRepresentatives`, `/Students/{{id}}/ApprenticeshipContract/Current`
  * GET `/Files/personPictures/{{studentId}}?token={{accessToken}}`
  * GET `/Events/{EventId}/SubscriptionDetails`
  * GET `/LessonPresences/?filter.ConfirmationStateId=219&filter.HasStudyCourseConfirmationCode==true`
  * GET `/LessonPresences/?filter.ConfirmationStateId=219&filter.HasStudyCourseConfirmationCode==false`
  * GET `/User/Settigs/Cst`
* X-Role-Restriction: `LessonTeacherRole` -> Fachlehrkräfte, die als Ressource erfasst sind und mind. eine Lektionsbelegung haben
* Scrollposition wird wiederhergestellt beim Wechsel vom Dossier

### Header
* Anzeige der aktuellen Lektion des heutigen Tages. Wird die Seite neu geladen, wird die aktuelle Lektion gemäss Uhrzeit aktualisiert. Findet heute keine Lektion statt, erscheint ein entsprechender Text.
* Lektionen mit gleicher Lehrkraft und Zeit werden zusammen dargestellt, alle Lernenden in alphabetischer Reihenfolge
* Zeile 1:
  * Datum mit Kalender und Datepicker in der Browsersprache, Anzeige der ersten Lektion des gewählten Tages (ausser bei heute)
  * `LessonPresences.LessonDateTimeFrom` Datum der Lektion (Datumteil)
  * `LessonPresences.LessonDateTimeFrom` `LessonPresences.LessonDateTimeTo` Zeit (von/bis) der Lektion ISO 8601 lokale Zeit (Zeitteil)
* Zeile 2: `LessonPresences.EventDesignation` Name der Lektion; bei mehreren zusammengeschlossenen Lektionen werden unterschiedliche `LessonPresences.EventDesignation` kommagetrennt dargestellt. Ist der Text auf einer Zeile zu lang, wird er ellipsiert.
* Zeile 3: `LessonPresences.StudyClassNumber` Klassennummer(n); mehrere Klassen werden kommagetrennt dargestellt. Ist der Text auf einer Zeile zu lang, wird er ellipsiert.
* Zeile 4: Counter anwesend, abwesend, zu kontrollieren, abwesend in Vorlektionen des aktuellen Tages
* Dropdown mit den eigenen Lektionen des heutigen Tages. Die in der Präsenzkontrolle (im Hintergrund) angezeigte Lektion ist im Dropdown blau hinterlegt. In der Tablet und Desktop-Ansicht nimmt das Dropdown nicht die gesamte Breite ein. Ist der Text auf einer Zeile zu lang, wird er ellipsiert.
  * Zeile 1: `LessonPresences.LessonDateTimeFrom`-`LessonPresences.LessonDateTimeTo`
  * Zeile 2: `LessonPresences.EventDesignation`
  * Zeile 3: `LessonPresences.StudyClassNumber` Klassennummer(n); mehrere Klassen werden kommagetrennt dargestellt

### Weitere Elemente
* Spinner nur beim Wechsel auf anderen Kalendertag (nicht beim Laden der aktuellen Lektion)
* Volltextsuche: Filter, der die Liste der Lernenden nach "Nachname" und "Vorname" filtert (Client-seitig), keine Limitierung auf Anzahl Buchstaben bei Eingabe, Suchbegriff löschen über X
* Foto- oder Listenansicht
  * Initial Fotoansicht
  * Einstellung wird in den Benutzereinstellungen gespeichert, Key `"presenceControlViewMode": {"presenceControl":"grid/list"}`
  * Anordnung der Kacheln von links nach rechts und von oben nach unten (Listenansicht: 1 Zeile pro Person)
  * Fotoansicht: Fotos rechteckig 4:3; ohne Foto: Platzhalterbild wird angezeigt (Fallback über Angabe einer zweiten URL beim `background-image`)
* Gruppeneinteilung
  * `/Events/{EventId}/SubscriptionDetails` Anzeige des Icons Gruppe, wenn Anmeldedetail ID 3843 "Gruppe" auf den betroffenen Modulanlässen hinterlegt ist
    * Bei gleichzeitigem Unterricht (mehrere Events) muss der Request für jeden Event gemacht werden
    * Wenn bei gleichzeitigem Unterricht bei einem Event das AD nicht vorhanden ist, wird die Gruppeneinteilung nicht angeboten
  * Tabelle zur Einteilung der Gruppen mit Multiselektion
    * Stift aktiv ab 1 selektierten Person -> Modal zur Auswahl der Gruppe
    * Tabelle sortierbar nach Name und nach Gruppe (zur Kontrolle der Einteilung)
  * Auswahl wird in den Benutzereinstellungen als Array gespeichert und geladen `presenceControlGroupView`: `[ {"eventId": 1234, "group": "A"},{"eventId": 5678, "group": "B"} ]`
    * Bei Auswahl einer anderen Gruppe wird der entsprechende Eintrag in den Benutzereinstellungen aktualisiert
    * Bei Auswahl keiner Gruppe wird der entsprechende Eintrag in den Benutzereinstellungen gelöscht
  * Lesen einer Gruppe: `/Subscriptions/{RegistrationRef.Id}/SubscriptionDetails`, Suche nach `VssId` = 3843, Eigenschaft `Value` = aktueller Wert
  * Anzeige und Auswahl: Eigenschaften `DropdownItems.Key`, `DropdownItems.Value`
  * Schreiben einer Gruppe: `PUT /SubscriptionDetails/{SubscriptionDetails.Id}`

### Liste der Lernenden
* `LessonPresences.StudentFullName` Nachname Vornamen; Sortierung A-Z
* `LessonPresences` beinhalten alle Lernenden, unabhängig vom Status (Hinweis: Einschränkung auf Lektionen von Anmeldungen mit OK-Status)
* Gruppierung der Liste nach `LessonRef.Id`

### Blocklektionen
* Kriterien: gleiche Lehrkraft, gleiche Klasse(n), max. 30 Minuten Abstand zwischen den Lektionen (damit inkl. grosse Pause aber exkl. Mittagspause)
  => von gleicher Lehrkraft unterrichtete Fächer gelten auch als Blocklektionen, wenn Fächer (Modulanlässe) anders heissen (Grund: vereinfachte Erfassung von Abwesenheiten)
* `LessonPresences.StudentRef.Id` ist identisch und Statuswechsel ist gemäss Regeln unten erlaubt. Blocklektionen sind per Default alle ausgewählt und alle abwählbar
* Die Lektion, von der aus der Aufruf des Modals erfolgt, ist fett markiert

### Präsenzstatus
* `LessonPresence.PresenceTypeRef.Id == PresenceTypes.Id` Mapping zum Status
* Status Anzeige
  * Abwesend (rot): `PresenceTypes.isAbsence || PresenceTypes.IsDispensation || PresenceTypes.IsHalfDay && settings.unconfirmedAbsenceStateId`
  * Anwesend (grün): alle anderen `PresenceTypes` oder kein `PresenceTypes`
  * Zu kontrollieren (orange): `ConfirmationStateId === settings.checkableAbsenceStateId`
* Statuswechsel:
  * Zu kontrollieren > Abwesend > Anwesend > Abwesend > Anwesend etc.
  * Beim Statuswechsel von orange auf rot bleibt der Grund erhalten
  * Ein Statuswechsel ist erlaubt, wenn eine der folgenden Bedingungen erfüllt ist:
    * Kein PresenceType und `LessonPresences.ConfirmationStateId === null`
    * Default Absenz (`PresenceType.Id === settings.absencePresenceTypeId`) und `LessonPresences.ConfirmationStateId === settings.unconfirmedAbsenceStateId`
    * Zu kontrollieren
  * Statuswechsel von abwesend (ohne Grund) > anwesend: `/LessonPresences/Reset` mit `WithComment: true`
* `PresenceTypes.Designation` Statusname; wird angezeigt, wenn
  * der Status "zu kontrollieren" ist
  * ein Statuswechsel nicht erlaubt ist
* Workaround für `PUT /LessonPresences/Edit`:
  * Wenn `PresencesType.Id === settings.absencePresenceTypeId`: `ConfirmationValue=settings.unconfirmedAbsenceStateId`
  * Sonst: `ConfirmationValue` wird nicht mitgeschickt
* Beim Statuswechsel gibt es ein Debouncing von 3 Sekunden. Alle Statusänderungen (über mehrere Schüler hinweg) werden also gesammelt und erst bei einer Inaktivität von 3 Sekunden ausgeführt.
  * Der Statuswechsel wird optimistisch gerendert, d.h. ist gleich nach dem Klick sichtbar. Bei einem Fehler wird auf den vorherigen Status zurückgesetzt.
  * Bei einem Statuswechsel des gleichen Schülers mit zwei Klicks innerhalb 3 Sekunden, wird nur ein Request ausgeführt.
  * Bei einem Statuswechsel von unterschiedlichen Schülern (mit mehreren Klick, mit Pause < 3 Sekunden) werden die nötigen Requests nach `LessonId` gruppiert ausgeführt.
  * Dieses Feature kommt allerdings bei Blocklektionen kaum zum Zug, da wegen der Lektionenwahl im Dialog die Aktionen mehrheitlich länger als 3 Sekunden dauern.

### Hinweis zu offenen Absenzen
* Wenn offene Absenzen vorhanden sind, erscheint ein roter Hinweis unter dem Namen. Klick auf Hinweis führt auf Lernenden-Profil.
* Daten werden analog "Offene Absenzen" geladen (zwei Requests – Fachlehrkraft sieht Markierung nur, wenn nicht die Klassenlehrkraft die Absenzen bestätigt).
* Aktualisieren, wenn Modul neu geladen oder ein anderer Tag gewählt wird. Plus Polling, dessen Zeit in `settings.js` definiert werden kann.

### Hinweis zu Abwesenheiten in Vorlektionen des aktuellen Tages anderer Lehrkräfte
* Info-Button erscheint bei Lernenden, sofern Absenzen anderer Fachlehrkräfte am ausgewählten Tag vor der aktuell angezeigten Lektion bestehen.
* Unabhängig von der `ConfirmationStateId`, gilt also für alle 4 `ConfirmationStates`
* Endpunkt `/LessonTeachers/except/{TeacherTokenIdPerson}/LessonAbsences?expand=LessonRef&filter.Student=;{id};{id}`, Einschränkung auf die in der aktuellen Lektion aufgeführten Lernenden
* Mit Klick auf den Info-Button erscheint ein Modal mit `LessonPresences.LessonDateTimeFrom`-`LessonPresences.LessonDateTimeTo` `LessonPresences.EventDesignation`: `LessonPresences.Type`

### Vorfall erfassen
* Vorfälle via `/PresenceTypes`, Filter `Active && IsIncident`
* Update Endpunkt `/LessonPresences/Edit`; Body: `{"LessonIds":[],"PersonIds":[],"PresenceTypeId":(Id)}`, debouncing wie beim Statuswechsel
* Vorfälle können nur erfasst werden, wenn der Präsenzstatus anwesend (grün) ist
* Der Radiobutton "Kein Vorfall" ist vorausgewählt, wenn noch kein Vorfall erfasst wurde
* Ein erfasster Vorfall kann über den obersten Eintrag "Kein Vorfall" gelöscht werden

### Lernenden-Profil
* `/Students` bei Klick auf Foto oder Namen
  * `Students.FullName` Nachname Vornamen
  * `Students.Birthdate` Geburtsdatum
  * `Students.Gender` Geschlecht: Unterstützt werden M, F und X (X steht für das Geschlecht Divers)
* Rubriken
  * Inhalte werden lazy geladen beim Öffnen der Rubrik
  * Counts über Statistik-Endpunkt `/LessonPresences/Statistics?filter.StudentRef=={id}`
  * Paginierung wird nicht berücksichtigt (kein Weiterladen)
* Rubrik Adresse
  * `Students.AddressLine1`, `Students.AddressLine2`, `Students.PostalCode`, `Students.Location` Adresse
  * `Students.PhonePrivate`, `Students.PhoneMobile` Telefon
  * `Students.DisplayEmail` E-Mail
* Rubrik Gesetzliche Vertretung: `/Students/{{id}}/LegalRepresentatives`: Liste; falls kein GV: leere Liste
  * IN Request auf `/Persons`
  * `Persons.LastName` `Persons.FirstName` Name
  * `Persons.AddressLine1`, `Persons.AddressLine2`, `Persons.Zip`, `Persons.Location` Adresse
  * `Persons.PhonePrivate`, `Persons.PhoneMobile` Telefon
  * `Persons.DisplayEmail` E-Mail, sonst `Persons.Email`, sonst `Persons.Email2`
  * GV 1 und 2 untereinander
* Rubrik Lehrbetrieb: `/Students/{{id}}/ApprenticeshipContracts/Current` mit `/ApprenticeshipManagers/{Id}` und `/JobTrainers/{Id}`
  * Lehrbetrieb über `/ApprenticeshipManagers`:
    * Adresse: `CompanyName`, `CompanyNameAddition`, `AddressLine1`, `AddressLine2`, `PostalCode` `Location`
    * Koordinaten: `BusinessPhone` Telefon Geschäft `Email`
  * Lehrzeit: `ApprenticeshipContracts.ContractDateFrom`, `ApprenticeshipContracts.ContractDateTo`
  * Berufsbildner/in über `/JobTrainers`:
    * Name: `LastName` `FirstName`
    * Koordinaten: `PhoneBusiness`, `PhoneMobile`, `Email`
* Rubrik Gemeldete Absenzen: `/LessonPresences/?filter.StudentRef=={id}&filter.ConfirmationStateId=={settings.checkableAbsenceStateId}`
* Rubrik Offene Absenzen: Gleich geladen wie im Arbeitsgebiet [Offene Absenzen](https://github.com/erz-mba-fbi/absenzenmanagement/wiki/Content-design#offene-absenzen)
  * Bearbeiten via Icon Bleistift
  * Nach Bearbeitung zurück auf Lernenden-Profil
* Rubrik Entschuldigte Absenzen: `/LessonPresences/?filter.StudentRef=={id}&filter.ConfirmationStateId=={settings.excusedAbsenceStateId}`
* Rubrik Unentschuldigte Absenzen: `/LessonPresences/?filter.StudentRef=={id}&filter.ConfirmationStateId=={settings.unexcusedAbsenceStateId}`
* Rubrik Vorfälle: `/LessonPresences/?filter.StudentRef=={id}&filter.TypeRef=;{Id von allen /PresenceTypes welche IsIncident==true haben}`
* Rubrik Halbtage: `/LessonPresences/?filter.StudentRef=={id}&filter.TypeRef=={settings.halfDayPresenceTypeId}`; nur angezeigt, wenn `Active==true`

### Query-String (Parameter)
* `date=yyyy-mm-dd`
* `lesson={lessonId}`
* `viewMode=grid` oder `list`

***
## Offene Absenzen
* Endpunkte
    * GET `/LessonPresences/?filter.ConfirmationStateId==219&filter.HasStudyCourseConfirmationCode==true`
    * GET `/LessonPresences/?filter.ConfirmationStateId==219&filter.HasStudyCourseConfirmationCode==false`
    * GET `/Persons/?filter.Id=={personId}&fields=FormOfAddress,Email`
    * GET `/PresenceTypes`
    * GET `/DropDownItems/AbsenceConfirmationStates`
    * GET `/User/Settigs/Cst`
* X-Role-Restriction:
  * `LessonTeacherRole` wenn `HasStudyCourceConfirmationCode==false` -> Fachlehrkräfte, die als Ressource erfasst sind
  * `ClassTeacherRole` wenn `HasStudyCourceConfirmationCode==true` -> Klassenlehrkräfte, die als Ressource erfasst sind
* Scrollposition wird wiederhergestellt beim Wechsel vom Detail und von Bearbeiten auf die Liste sowie beim Wechsel vom Bearbeiten auf das Detail

### Liste
* Sind keine Einträge vorhanden, wird ein entsprechender Text angezeigt
* Volltextsuche: Filter, der die Liste der Lernenden nach "Nachname", "Vorname" und "Klasse" filtert, keine Limitierung auf Anzahl Buchstaben bei Eingabe, Suchbegriff löschen über X
* Sortierung
  * `Sort1` nach Name (A-Z), `Sort2` nach Datum (älteste Absenz zuerst) (Default)
  * `Sort1` nach Name (Z-A), `Sort2` nach Datum (älteste Absenz zuerst)
  * `Sort1` nach Name (A-Z), `Sort2` nach Datum (neuste Absenz zuerst)
* Pro Lernende und Tag wird 1 Eintrag angezeigt
* Sobald mind. 1 Absenz ausgewählt wurde, kann die Aktion "Bearbeiten" erfolgen
* Bei Klick auf "Bearbeiten" (Icon Bleistift) kommt der Dialog zur Bestätigung der Absenz
* Bei Klick auf den Namen kommt der Detail-Dialog zu den abwesenden Lektionen

### Detail
* `LessonPresences.EventDesignation`, `LessonPresences.StudyClassNumber`
* `LessonPresences.TeacherInformation`
* `LessonPresences.LessonDateTimeFrom` (Datumteil), vor {X} Tagen
* `LessonPresences.LessonDateTimeFrom`-`LessonPresences.LessonDateTimeTo`, 
* `PresenceTypes.Designation` Grund
* Sobald mind. 1 Eintrag ausgewählt wurde, kann die Aktion "Bearbeiten" erfolgen
* Über die Checkbox "Alle" können alle Einträge zusammen ausgewählt werden
* E-Mail zur Erinnerung verschicken via Brief-Icon (immer aktiv):
  * Mit Klick auf das Icon wird das auf dem Client installierte E-Mail-Programm geöffnet
  * Betreff: Erinnerung offene Absenzen | Rappel sur les absences en suspens
  * Endpunkt `/LessonPresences`
    * Im Body werden alle offenen Absenzen der Schülerin aufgeführt (eine Selektion einzelner Einträge hat keine Auswirkung)
    * Bitte entschuldigen Sie folgende offenen Absenzen: | Veuillez excuser les absences en suspens suivantes :
    * `LessonPresences.EventDesignation`, `LessonPresences.LessonDateTimeFrom` (Datumteil), `LessonPresences.LessonDateTimeFrom`-`LessonPresences.LessonDateTimeTo`, `LessonPresences.Type`
    * Deutsch-S1, 22.04.2021, 09:00-09:45, Krankheit
  * Endpunkt `/Persons/?filter.Id=={personId}&fields=FormOfAddress,Email`
    * Empfängeradresse: Eigenschaft `E-Mail`
    * E-Mail in der Token-Sprache (Sprache von Evento Web der Lehrperson/Absenderin)

### Bearbeiten
* Auswahl entschuldigt oder unentschuldigt
  * entschuldigt: Id des entsprechenden `ConfirmationValue`, `AbsenceTypeId` des ausgewählten Grundes
  * unentschuldigt:  Id des entsprechenden `ConfirmationValue`, `AbsenceTypeId` von abwesend
* Liste mit Gründen:
  * Erscheint nur, wenn für mind. eine Lektion noch kein Grund erfasst wurde
  * Der Grund wird nur für Absenzen übernommen, bei denen noch kein Grund erfasst wurde
  * Sortierung nach `Sort`
  * `/PresenceTypes/?filter.NeedsConfirmation==true&filter.IsAbsence==true&filter.Active==true`
* Nach der Bearbeitung zurück auf Einstieg "Offene Absenzen": In `OpenAbsencesEdit.navigateBack`, wenn `this.openAbsencesService.currentDetail`, mit `OpenAbsencesService.getUnconfirmedAbsences(personId, date).pipe(take(1))` die Einträge holen und wenn leere Liste, statt aufs Detail zur Liste.

***
## Absenzen bearbeiten (suchen, erfassen, löschen)
* Endpunkte
  * GET `/PresenceTypes/`
  * GET `/DropDownItems/AbsenceConfirmationStates`
  * GET `/Students`
  * GET `/LessonPresences/`
  * GET `/User/Settigs/Cst`
* Zugriff:
  * Fachlehrkraft: alle Lernenden der eigenen Lektionen
  * Klassenlehrkraft: alle Lektionen der Lernenden der eigenen Klasse(n)
  * Absenzen-Administrator/in: alle Lektionen aller Lernenden

### Volltextsuche: Kriterien
* Mind. 1 Feld muss einen Wert haben, damit die Suche durchgeführt werden kann 
* Die Felder sind "Typeahead-Felder" und werden lazy geladen, wenn ein Suchterm eingegeben wird; Suche ab 3 Zeichen
* Suchbegriff löschen über X
* Kriterien mit Dropdowns:
  * Name GET `/Students?filter.FullName=~*john*`
  * Fach GET `/EducationalEvents/CurrentSemester?fields=Id,Designation,Number&filter.Designation=~*math*`; Anzeige vom Typeahead: `Desination (Number)`
  * Klasse GET `/StudyClasses/?fields=Id,Number,IsActive&?filter.Number=~*DHF2018a*`, nur aktive Klassen (OK-Status)
  * Datum von
  * Datum bis
* Kriterien mit Multiselect:
  * Status GET `/DropDownItems/AbsenceConfirmationStates`, Sortierung nach `Value`
  * Grund GET `/PresenceTypes?filter.Active==true`, Sortierung nach `Sort`
  * Vorfall GET `/PresenceTypes?filter.IsIncident==true&filter.Active==true`, Sortierung nach `Sort`

### Tabelle
* Die Tabelle wird erst angezeigt, wenn die Suche durchgeführt wurde und Resultate gefunden wurden; gibt es keine Resultate wird stattdessen ein entsprechender Text angezeigt
* Sortierung: Name (alphabetisch), Datum (aufsteigend) und Zeit (aufsteigend) `&sort=StudentFullName.asc,LessonDateTimeFrom.asc`
* Sobald mind. 1 Eintrag ausgewählt wurde, kann die Aktion "Bearbeiten" erfolgen
* Über die Checkbox "Alle" können alle Einträge zusammen ausgewählt werden
* Bei Klick auf "Bearbeiten" (Icon Bleistift) kommt der Dialog zur Bearbeitung der Präsenzinformation
* Spalten:
  * Präsenz: siehe [Präsenzkontrolle - Präsenzstatus](https://github.com/erz-mba-fbi/absenzenmanagement/wiki/Content-design#präsenzstatus)
  * `StudentFullName`; `EventDesignation`, `StudyClassNumber` Name; Fach, Klasse
  * `LessonDateTimeFrom` - `LessonDateTimeTo` Datum (Teil)
  * `LessonDateTimeFrom` - `LessonDateTimeTo` Zeit (Teil)
  * `ConfirmationStateId` -> `DropDownItems/AbsenceConfirmationStates.Value` Status
  * `TypeRef` -> `PresenceTypes.Designation` Grund / Vorfall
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
* Klick auf den Namen führt auf das Lernenden-Profil

### Bearbeiten
* Absenz: Dropdown entschuldigt
    * Sortierung nach `Sort`
    * `NeedsConfirmation==true && Id!==settings.absencePresenceTypeId && Active==true`
    * Ist in der/den ausgewählten Lektion/en der gleiche Grund vorhanden, wird er als Vorauswahl eingeblendet
    * Ist ein Grund vorhanden, wird er mit "zu bestätigen" bzw. "zu kontrollieren" übernommen
* Freier Halbtag wird nur angezeigt, wenn `PresenceTypes?filter.Active==true`
* Vorfall: Dropdown
  * Sortierung nach `Sort`
  * `IsIncident==true && Active==true`

**Bulk requests**

Alle Lektionen pro Lernende werden zusammengefasst. Bsp.: `{"LessonIds":[7395494,7395495,7395496],"PersonIds":[41001],"AbsenceTypeId":12,"ConfirmationValue":220}`

* Absenz:
  * entschuldigt: `/LessonPresences/Edit` mit `PresenceTypeId: Id des ausgewählten PresenceType im Dropdown`, `ConfirmationValue: settings.excusedAbsenceStateID`
  * unentschuldigt: `/LessonPresences/Edit` mit `PresenceTypeId: settings.absencePresenceType`, `ConfirmationValue: settings.unexcusedAbsenceStateID`
  * zu bestätigen: `/LessonPresences/Edit` mit `PresenceTypeId: settings.absencePresenceType`, `ConfirmationValue: settings.unconfirmedAbsenceStateID`
* Dispensation: `/LessonPresences/Edit` mit `PresenceTypeId: settings.dispensationPresenceTypeID`, `ConfirmationValue: null`
* Freier Halbtag: `/LessonPresences/Edit` mit `PresenceTypeId: settings.halfdayPresenceTypeID`, `ConfirmationValue: null`
* Vorfall: `/LessonPresences/Edit` mit `PresenceTypeId` des entsprechenden Vorfalls, `ConfirmationValue: null`
* Anwesend: `/LessonPresences/Reset` mit `WithComment: true`

***
## Auswertung
* Endpunkte
  * GET `/PresenceTypes`
  * GET `/Students`
  * GET `/LessonPresences/Statistics`
  * GET `/CrystalReport`
  * GET `/User/Settigs/Cst`
* Zugriff:
  * Fachlehrkraft: alle Lernenden der eigenen Lektionen
  * Klassenlehrkraft: alle Lektionen der Lernenden der eigenen Klasse(n)
  * Absenzen-Administrator/in: alle Lektionen aller Lernenden

### Volltextsuche: Kriterien
* Mind. 1 Feld muss einen Wert haben, damit die Suche durchgeführt werden kann 
* Die Felder sind "Typeahead-Felder" und werden lazy geladen, wenn ein Suchterm eingegeben wird; Suche ab 3 Zeichen
* Suchbegriff löschen über X
* Kriterien mit Dropdowns:
  * Name `GET /Students?filter.FullName=~*john*`
  * Fach `GET /EducationalEvents/CurrentSemester?fields=Id,Designation,Number&filter.Designation=~*math*`; Anzeige vom Typeahead: `Designation (Number)`
  * Klasse `GET /StudyClasses/?fields=Id,Number,IsActive&?filter.Number=~*DHF2018a*`, nur aktive Klassen (OK-Status)

### Tabelle
* Die Tabelle wird erst angezeigt, wenn die Suche durchgeführt wurde und Resultate gefunden wurden; gibt es keine Resultate wird stattdessen ein entsprechender Text angezeigt
* Sortierung: Es kann nach jeder Spalte sortiert werden (asc/desc), aber gleichzeitig nur nach einer. Default: Alphabetisch nach Name `&sort=StudentFullName.asc`
* Sobald mind. 1 Eintrag ausgewählt wurde, kann die Aktion "Bearbeiten" erfolgen
* Spalten:
  * `StudentFullName` Name
  * `TotalAbsences` Total
  * `TotalAbsencesValidExcuse` Entschuldigt
  * `TotalAbsencesWithoutExcuse` Unentschuldigt
  * `TotalAbsencesUnconfirmed` Offen
  * `TotalIncidents` Vorfälle
  * `TotalHalfDays` Halbtage
* Paginierung: siehe [Absenzen bearbeiten - Tabelle](https://github.com/erz-mba-fbi/absenzenmanagement/wiki/Content-design#tabelle)
* Klick auf den Namen führt auf das Lernenden-Profil
* Report:
  * Aufruf: `/Files/CrystalReports/Praesenzinformation/{settings.report.statistics}?ids={LessonPresences.LessonRef_RegistrationRef.Id}&token={token}`, wobei die `Ids={LessonPresences.LessonRef_RegistrationRef.Id}` kommagetrennt in der URL aufgeführt werden
  * Einschränkung auf `filter.TypeRef=>0`
  * Request `/LessonPresences/?filter.StudyClassRef==5976&filter.TypeRef=>0&fields=LessonRef,RegistrationRef,StudentRef,EventRef,StudyClassRef,TypeRef`; wenn der Request leer ist, wird kein PDF-Icon angezeigt

***
## Liste der Anlässe
* Endpunkte
  * GET `/Courses/?expand=EvaluationStatusRef,AttendanceRef,Classes,FinalGrades&filter.statusId=;settings.eventlist.statusfilter`
  * GET `/StudyClasses/FormativeAssessments?filter.IsActive==true` nur für X-Role-Restriction `ClassTeacherRole` entspricht dem Anlass-Code "Bewertung durch Lehrperson aktiv"
  * GET `/StudyClasses/?filter.IsActive==true` nur für X-Role-Restriction `ClassTeacherRole`
  * GET `/UserSettings/Cst`
* X-Role-Restriction:
  * `TeacherRole`
  * `ClassTeacherRole` wenn im Token die `roles: ClassTeacherRole` vorhanden ist

### Liste
* Volltextsuche: Filter, der die Spalten "Bezeichnung" und "Bewertung", keine Limitierung auf Anzahl Buchstaben bei Eingabe, Suchbegriff löschen über X
* Sortierung: alphabetisch nach Bezeichnung
* `Courses` Fächer: `Designation`, `Classes[x].Number` (kommagetrennt)
* `StudyClasses` Klassen: `Number` -> Link gemäss `settings.eventlist.eventdetail` > Platzhalter `{id}` wird mit der ID des Objekts ersetzt
* `DateFrom`-`DateTo` Anlassdatum von/bis
AttendanceRef.StudentCount
* Anlässe mit folgenden Bedingungen werden dargestellt:
  * Modulanlässe und Kurse: Status gemäss `settings.eventlist.statusfilter`
  * Klassen: `/StudyClasses/?filter.IsActive==true` Der Status der Klasse ist aktiv
  * `EvaluationStatusRef.HasReviewOfEvaluationStarted === false || FinalGrades === null (expand=FinalGrades)`

### Bewertung
* Bewertung
  * Events aus dem Endpunkt `/StudyClasses/FormativeAssessments` Der Anlass-Code "Bewertung durch Leitungsperson" ist gesetzt
  * Link gemäss `settings.eventlist.evaluation` > Platzhalter `{id}` wird mit der ID des Objekts ersetzt
* Bewertung bis `EvaluationStatusRef.EvaluationUntil` 
  * `EvaluationStatusRef.HasEvaluationStarted === true && EvaluationStatusRef.EvaluationUntil >= Date.Now && EvaluationStatusRef.HasTestGrading === false`
  * Link gemäss `settings.eventlist.evaluation` > Platzhalter `{id}` wird mit der ID des Objekts ersetzt
* Zwischenbewertung 
  * `EvaluationStatusRef.HasEvaluationStarted === true && EvaluationStatusRef.EvaluationUntil === null && EvaluationStatusRef.HasTestGrading === false`
  * Link gemäss `settings.eventlist.evaluation` > Platzhalter `{id}` wird mit der ID des Objekts ersetzt
* Tests erfassen (Link auf Tests)
  * Label gemäss `locals.{lang}.events.state.events.state.add-tests` > `EvaluationStatusRef.HasTestGrading === true && EvaluationStatusRef.HasEvaluationStarted === false`
  * Label gemäss `locals.{lang}.events.state.intermediate-rating` > `EvaluationStatusRef.HasTestGrading === true && EvaluationStatusRef.HasEvaluationStarted === true && EvaluationStatusRef.EvaluationUntil === null`
  * Label gemäss `locals.{lang}.events.state.rating-until` > `EvaluationStatusRef.HasTestGrading === true && EvaluationStatusRef.HasEvaluationStarted === true && EvaluationStatusRef.EvaluationUntil >= Date.Now`

***
## Meine Absenzen
* Endpunkte
  * GET `/Students/{Id}/LessonAbsences`
  * GET `/Students/{Id}/LessonIncidents`
  * GET `/Students/{Id}/LessonDispensations`
  * GET `/Students/{Id}/TimetableEntries/CurrentSemester?filter.Id=;{LessonIncidents.Id;LessonAbsences.Id}&fields=Id,From,To,EventNumber,EventDesignation,EventManagerInformation`
  * GET `/CrystalReports`
  * GET `/PresenceTypes`
  * GET `/UserSettings/Cst`
  * PUT `/LessonPresences`

### Absenzen melden
* Datepicker
  * Datumsauswahl obligatorisch
  * Keine Datumsauswahl in der Vergangenheit (vor heute) möglich
  * Wird "Datum von" geändert, übernimmt "Datum bis" automatisch diesen Wert, wenn noch leer
* Anzeige der Lektionen:
  * Lektionsdaten laden via `/Students/{token.payload.id_person}/TimetableEntries/CurrentSemester?filter.From=>yyyy-mm-dd&filter.To=<yyyy-mm-dd&&fields=Id,From,To,EventNumber,EventDesignation,EventManagerInformation`
  * Offene Absenzen, entschuldigte und unentschuldigte Absenzen laden via `/Students/{token.payload.id_person}/LessonAbsences?filter.LessonRef=;{TimetableEntries.Id}`
  * Vorfälle laden via `/Students/{token.payload.id_person}/LessonIncidents?filter.LessonRef=;{TimetableEntries.Id}`
  * Dispensationen laden via `/Students/{token.payload.id_person}/LessonDispensations?filter.LessonRef=;{TimetableEntries.Id}`
  * Absenzgründe laden via `/PresenceTypes`, Filter `Active && NeedsConfirmation && IsAbsence`

* Bearbeiten der Lektionen
  * Sobald mind. 1 Eintrag ausgewählt wurde, kann die Aktion "Bearbeiten" erfolgen
  * Über die Checkbox "Alle" können alle Einträge zusammen ausgewählt werden
  * Nur Lektionen mit Präsenzinformationsstatus anwesend können bearbeitet werden. Bei den anderen wird das entsprechende Symbol (rotes X, oranges ?) und ggf. ein erfasster Grund angezeigt.
  * Halbtag als Grund anzeigen, wenn `PresenceTypes?filter.Active==true`
  * Die Angabe eines Grundes ist obligatorisch
  * `LessonPresences/Edit` mit Body `{"LessonIds":[],"PersonIds":[],"PresenceTypeId":(Id)}`

### Offene Absenzen
* Laden via `/Students/{token.payload.id_person}/LessonAbsences?filter.LessonRef=;{TimetableEntries.Id}`
* Es werden nur LessonIds verarbeitet, die mit dem Endpunkt `/TimetableEntries` geliefert werden
* Absenzgründe laden via `/PresenceTypes` mit Filter `Active && NeedsConfirmation && IsAbsence`
* Grund erfassen oder ändern: `LessonPresences/Edit` mit Body `{"LessonIds":[],"PersonIds":[],"PresenceTypeId":(Id)}`
* Es muss ein Grund erfasst sein, damit der Report für die Lektion aufgerufen werden kann; sonst: Hinweis dazu erscheint
* Sobald mind. 1 Lektion mit Grund und keine ohne Grund ausgewählt wurde, kann die Aktion "Drucken" erfolgen
* Der Availability Check für den Report wird mit allen offenen Absenzen gemacht: `/CrystalReports/AvailableReports/Person?ids={studentConfirmationReportId in settings.js}&keys={Id}`, wobei die `Ids={LessonAbsences.LessonRef.Id_RegistrationId}` kommagetrennt aufgeführt werden
* Aufruf Report: `/Files/CrystalReports/Praesenzinformation/{settings.report.confirmationStudent}?ids={LessonAbsences.LessonRef.Id_RegistrationId}&token={token}`, wobei die `Ids={LessonAbsences.LessonRef.Id_RegistrationId}` kommagetrennt in der URL aufgeführt werden

### Weitere Absenzen und Vorfälle
* Es werden nur LessonIds verarbeitet, die mit dem Endpunkt `/TimetableEntries` geliefert werden
* Rubrik Gemeldete Absenzen: laden via `/Students/{token.payload.id_person}/LessonAbsences`
* Rubrik Entschuldigte Absenzen: laden via `/Students/{token.payload.id_person}/LessonAbsences`
* Rubrik Unentschuldigte Absenzen: laden via `/Students/{token.payload.id_person}/LessonAbsences` 
* Rubrik Vorfälle: laden via `/Students/{token.payload.id_person}/LessonIncidents`
* Absenzen und Vorfälle anreichern via `/Students/{token.payload.id_person}/TimetableEntries?filter.Id=;{LessonIncidents.Id;LessonAbsences.Id}&fields=Id,From,To,EventNumber,EventDesignation,EventManagerInformation`

***
## Mein Profil
* Endpunkte
  * GET `Persons/me` (nur ausgefüllte Felder werden angezeigt)
  * GET `/DropDownItems/StayPermits`
  * GET `/Students/{Id}/LegalRepresentatives`
  * GET `/Students/{Id}/ApprenticeshipContracts/Current`
  * GET `/DropdownItems/StayPermits`
  * GET `/CrystalReports/AvailableReports`
  * GET `/UserSettings/Cst`
* Zugriff:
  * alle eingeloggten Personen
* Einblenden von Report: `/CrystalReports/AvailableReports/Person?ids={personMasterDataReportId in settings.js}&keys={id}`
* Foto rechteckig 4:3; falls kein Foto: Platzhalterbild wird angezeigt (Fallback über Angabe einer zweiten URL beim `background-image`)
* `Persons.LastName` `Persons.FirstName` `Persons.MiddleName` (`Persons.Gender`) Nachname Vornamen Weitere Vornamen (Geschlecht)
* `Persons.Birthdate` Geburtsdatum
* `Persons.Email` E-Mail-Adresse (dies ist die E-Mail für das Login)
* `Persons.SocialSecurityNumber` Sozialversicherungsnummer
* `Persons.HomeTown` Heimatort; wenn leer: `Persons.Nationality` Staatsangehörigkeit
* `Persons.NativeLanguage` Erstsprache
* `Persons.StayPermit` Aufenthaltsbewilligung; Text via `/DropDownItems/StayPermits`
* `Persons.StayPermitExpiry` Ablauf der Aufenthaltsbewilligung
* Rubrik Adresse:
  * `Persons.AddressLine1`, `Persons.AddressLine2`, `Persons.Zip` `Persons.Location` Adresse
  * Folgende Felder können mutiert werden:
    * `Persons.PhonePrivate` Telefon privat; nicht validiert aber Telefonfeld (Tastatur wird bei Mobile angepasst)
    * `Persons.PhoneMobile` Mobiltelefon; nicht validiert aber Telefonfeld (Tastatur wird bei Mobile angepasst)
    * `Persons.Email2` E-Mail-Adresse privat; wird mit Angular-Bordmitteln validiert
* Rubrik Korrespondenzadresse: Persons.CorrespondanceAddress
* Rubrik Rechnungsadresse: `Persons.BillingAddress`
* Rubrik Gesetzliche Vertretung: `/Students/{{id}}/LegalRepresentatives`; die Rubrik wird nur angezeigt, wenn die Person unter 18 Jahre alt ist und eine gesetzliche Vertretung hat oder `LegalRepresentatives.RepresentativeAfterMajority = true`
* Rubrik Lehrbetrieb: `/Students/{{id}}/ApprenticeshipContracts/Current`
  * Lehrbetrieb über `/ApprenticeshipManagers/{Id}`:
    * Adresse: `CompanyName`, `CompanyNameAddition`, `AddressLine1`, `AddressLine2`, `PostalCode` `Location`
    * Koordinaten: `BusinessPhone` Telefon Geschäft `Email`
  * Lehrzeit: `ApprenticeshipContracts.ContractDateFrom`, `ApprenticeshipContracts.ContractDateTo`
  * Berufsbildner/in über `/JobTrainers/{Id}`:
    * Name: `LastName` `FirstName`
    * Koordinaten: `PhoneBusiness`, `PhoneMobile`, `Email`

***
## Einstellungen
* Initial load bei Start des Moduls GET `/UserSettings/Cst` speichern in `sessionStorage` mittels Key `userSettings`
* Löst der/die Benutzer/in eine Änderung der `/UserSettings/Cst` aus, wird mittels `PATCH /UserSettings/Cst` und im `sessionsStorage` genau diese Einstellung aktualisiert.

### Benachrichtigungen abonnieren
* Web (GUI), per E-Mail und/oder per SMS
* Einstellungen werden in den Benutzereinstellungen gespeichert, Key `"notification": {"gui":false/true,"mail":false/true,phoneMobile":false/true}`

### Benachrichtigungen im GUI (Glocke)
* Glocke von allen Arbeitsgebieten aus sichtbar
* Batch Count sichtbar bei Benachrichtigungen > 0
* Laden via Komponente Benutzereinstellungen `/UserSettings/Cst` `"Key": "notificationData" "Value": "JSON mit html data"`
* Klick auf Icon Abfalleimer zur Löschung einzelner Benachrichtigungen, Aktualisierung der Komponente `notificationData` in den Benutzereinstellungen `/UserSettings/Cst`, decrement-Zähler Glocke
* Button "Alle löschen", Aktualisierug der Komponente `notificationData` in den Benutzereinstellungen `/UserSettings/Cst`, Zähler Glocke auf 0
* Polling-Intervall via `settings.notificationRefreshTime`