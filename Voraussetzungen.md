* Das Web-Modul ist als Single Page Application (SPA) und unter einer MIT Lizenz realisiert
* Es gibt keine «Standalone» Version des Web-Moduls. Das Modul wird immer in eine andere Web-Applikation oder Website
integriert (z.B. EventoWeb).
* Authentifizierung ist nicht Aufgabe dieses Web-Moduls. Die Website in welche das Web-Modul integriert wird, hinterlegt 
das Token mit dem key `CLX.LoginToken` und Sprache `uiCulture` im `sessionStorage`, dass Modul hat ein Fallback auf den  `localStorage` und sorgt dafür, dass das Web-Modul nicht angezeigt wird, wenn der Benutzer ausgeloggt ist.
* Das Routing ist «hash-based» (z.B. #/praesenzkontrolle). Somit können einzelne Features auch direkt verlinkt werden.
* [CLX.Evento](https://www.swisslearninghub.com/produkte/evento/) ist in einer Version verfügbar, die den Scope Tutoring unterstützt.
* OAuth und Rest API sind vom Client, der das Modul ausführt, erreichbar.
* Das Modul ist zweisprachig; Umsetzung in `ngx-translate` gemäss folgender Prioritäten:
  1. HTML lang Attribut (de oder fr)
  2. "uiCulture" Wert im localStorage
  3. Browsersprache
  4. Defaultsprache Deutsch