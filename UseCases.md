<h1>Use Cases Online Shop</h1>

<h3>1. Registrieren</h3>

**precondtition** -

**main flow**

1. Der User gibt Name,Nachname,Straße,Nummer,Stadt,PLZ,Username und Passwort ein.</br>
2. Es wird überprüft ob alle Eingaben korrekt ausgefüllt sind.</br>
3. Die Daten werden in der Datenbank gespeichert</br>
4. Der User erhält eine Bestätigung für die Registrierung.</br>

**postcondition** -

**exceptional flow** Falls der user die Eingaben nicht korrekt ausgefüllt hat wird eine Fehlermeldung
                     aufgerufen.

<h3>2. Produkt hinzufügen</h3>

**precondition**

**main flow**
1. Der User gibt Produktname,Hersteller,Herkunftsland, Einzelpreis und ob das Produkt auf Lager ist oder nicht an.</br>
2. Es wird überprüft ob die Daten alle korrekt eingegeben wurden.</br>
3. Die eingegebenen Daten werden in der Datenbankgespeichert.</br>
4. Der user become eine Bestätigung, dass das Produkt hinzugefügt wurde.</br>

**postcondition**

**exceptional flow** Falls der User die Daten nicht korrekt eingegeben hat wird eine Fehler-
                     Nachricht ausgegeben.

<h3>3. Produkt ändern</h3>

**precondition**

**main flow**
1. Der User gibt Produktname,Hersteller und die Änderungen bei Herkunftsland, Einzelpreis und ob das Produkt auf Lager ist oder nicht an.</br>
2. Es wird überprüft ob die Daten alle korrekt eingegeben wurden.</br>
3. Die eingegebenen Daten werden in der Datenbankgespeichert.</br>
4. Der user become eine Bestätigung, dass das Produkt geändert wurde</br>

**exceptional flow** Falls der User die Daten nicht korrekt eingegeben hat wird eine Fehler-
                     Nachricht ausgegeben.
**exceptional flow** Falls es das Produkt nicht gibt wird eine Fehlermeldung ausgegeben.

<h3>4. Produkt löschen</h3>

**precondition**

**main flow**
1. Der User gibt den Produktnamen und den Hersteller an und drückt auf den Button löschen.</br>
2. Es wird überprüft ob es das Produkt gibt.</br>
3. Das Produkt wird aus der Datenbank gelöscht.</br>
4. Der user become eine Bestätigung, dass das Produkt gelöscht wurde.</br>

**exceptional flow** Falls das Produkt nicht in der Datenbank existiert wird eine Fehlermeldung 
                     ausgegeben.

<h3>5. Produkt suchen</h3>

**precondition**

**main flow**
1. Der User gibt den Produktnamen und den Hersteller an und drückt auf den Button suchen.</br>
2. Es wird überprüft ob es das Produkt gibt.</br>
3. Das Produkt wird geladen und im Browser gerendert.</br>

**exceptional flow** Falls das Produkt nicht in der Datenbank existiert wird eine Fehlermeldung 
                     ausgegeben.

<h3>6. Anmelden</h3>

**precondition**

**main flow**
1. Der User gibt seinen Ufernamen und das Passwort ein und drückt auf den Button "login".</br>
2. Es wird überprüft ob es den Ufernamen gibt und ob das Passwort korrekt ist.</br>
3. Der User hat sich erfolgreich angemeldet und wird zur nächsten Seite weitergeleitet.</br>

**postcondition**

**exceptional flow** Wenn es den Ufernamen nicht gibt oder das Passwort falsch ist, wird eine         
                     Fehlermeldung ausgegeben. Der User kann sich über den Link "Registrieren"
                     zur Registrieren-Seite weiterleiten lassen falls er sich noch nicht registriert
                     hat.


