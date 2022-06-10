In der Datei `settings.js` können diverse Einstellungen zum Verhalten des Moduls vorgenommen werden.
***
Generelle Konfigurationen
* `local` Das Modul ist zweisprachig (de-CH, fr-CH)
* `apiUrl` API Basis-URL
* `scriptsAndAssetsPath` Pfad zu den JavaScript-Bündel und dem Asset-Verzeichnis mit den Bild- und lokalen Dateien
* `paginationLimit` Defaultlimit für die Paginierung

Präsenzinformationsarten
* `absencePresenceTypeId` Id der Präsenzinformationsart, die eine Abwesenheit darstellt, wenn in der Präsenzkontrolle der Status auf rot (abwesend) geändert wird; wird in den Dropdowns nicht als Absenzgrund aufgeführt
* `latePresenceTypeId` Id der Präsenzinformationsart Verspätung
* `dispensationPresenceTypeId` Id der Präsenzinformationsart Dispensation
* `halfDayPresenceTypeId` Id der Präsenzinformationsart Freier Halbtag

Absenzbestätigungen
* `unconfirmedAbsenceStateId` Id des Absenzstatus "zu bestätigen"
* `unexcusedAbsenceStateId` Id des Absenzstatus "unentschuldigt"
* `excusedAbsenceStateId` Id des Absenzstatus "entschuldigt"
* `checkableAbsenceStateId` Id des Absenzstatus "zu kontrollieren"
* `unconfirmedAbsencesRefreshTime` Aktualisierungszeit des Hinweises "Offene Absenzen" in der Präsenzkontrolle

Reports
* `personMasterDataReportId` IdBericht des Reports unter Mein Profil (Stammblatt); 0 = kein Report
* `studentConfirmationReportId` IdBericht des Reports unter Meine Absenzen > Rubrik Offene Absenzen (Entschuldigungsformular); 0 = kein Report
* `evaluateAbsencesReportId` IdBericht des Reports unter Auswertung (Auswertung der Absenzen)
* `testsByCourseReportId` IdBericht des Reports unter Tests (Tests pro Fach)
* `testsBySubscriptionReportId` IdBericht des Reports unter Dossier > Bereich Noten resp. Meine Noten (Tests pro Person)

Gruppen
* `subscriptionDetailGroupId` IdAnmeldedetail des Anmeldedetails, welches auf dem Modulanlass zur Gruppeneinteilung hinterlegt sein muss

X-Role-Restriction
* `headerRoleRestriction` Rolle(n), die Requests in den unten aufgeführten Modulen ausführen dürfen. Der X-Role-Restriction Header wird nur anhand des settings.js gesetzt, wenn es einen entsprechenden Eintrag gibt und er nicht bereits im Request gesetzt ist.
  * `myAbsences`
  * `presenceControl` 
  * `openAbsences`
  * `editAbsences`

Benachrichtigungen
* `notificationRefreshTime` Polling-Intervall

Anlässe
* `eventlist`
  * `eventdetail` Link auf die Details des Anlasses
  * `evaluation` Link auf das Web-Modul "Noten- und Absenzeneingabe"
  * `statusfilter` ID Status, die in der Liste der Anlässe angezeigt werden