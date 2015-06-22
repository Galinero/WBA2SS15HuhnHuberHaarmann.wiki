# Dokumentation WBA2

## Aktuell
Basierend auf der Evaluation der Besprechung mit den Gruppenleitern,  wird die bisherige Implementation noch einmal genauer auf die REST-Tauglichkeit hin überprüft. Einer der Grundpfeiler der REST-Spezifikation ist CRUD, was sich dadurch äußert, dass das Beschaffen/Ändern etc.  von Informationen, über die standardisierten HTTP-Befehle GET, PUT, POST und DELETE erfolgt. Die bisherige Implementierung allerdings verwendete zum Ändern eines Produkts innerhalb der productscollection bislang auch POST-Befehle, die durch mongodb bereitgestellte Änderungsmethoden aufriefen. Um REST-Konformität zu erreichen, wird nun der Änderungsmechanismus auf PUT-Befehle umgestellt.

Ein weiteres Merkmal  der REST-Architektur ist das eindeutige Identifizieren von Ressourcen durch URIs. Insbesondere die Abstraktionsebenen von Ressourcen sind hieraus ersichtlich. Um dieser Anforderung in Gänze gerecht zu werden, werden die Ressourcen nun noch  klarer schon innerhalb der URI voneinander differenziert und insbesondere die Verschachtelungstiefe (z.B. /products/elektronik/123) wird einem Update unterzogen.

Auch die Anforderung der statuslosen Kommunikation war in der ursprünglichen Implementierung nicht komplett erfüllt. Ursprünglich existierte eine basketcollection, in der die gewünschten Produkte referenziert werden konnten. Da ein Einkaufswagen allerdings immer nur genau einem User zugeordnet werden soll, ist es sinnvoller dies bei der Implementierung zu berücksichtigen. Nun werden die gewünschten Produkte, statt in eine eigene collection ausgelagert, auch innerhalb der usercollection abgespeichert und klar dem entsprechenden User als Array zugeordnet.

Anschließend werden Use-Cases erstellt, anhand derer die Anforderungen an die Implementierung des anstehenden Dienstnutzers, überprüft werden können.

##Bis 08.06.:
Realisierung des Dienstgebers. Im Detail werden neben einem Anmeldungssystem und der Auslagerung der Userinformationen in eine usercollection innerhalb der mongodb-Datenbank, auch eine productscollection, sowie eine basketcollection erstellt. Innerhalb der productscollection, ist es nun möglich durch POST und GET Anfragen, Produkte hinzuzufügen, zu ändern, zu löschen, sowie allgemein nach Produktnamen zu suchen. Der Basket hingegen, zunächst nur rudimentär implementiert, ermöglicht es, einem festen User zugeordnet, einzelne Produkte zuzuordnen.


##Bis 18.05. Reevaluierung
Das vorige Exposé hält der Evaluation nicht Stand! Insbesondere die Kriterien des Dienstgeber/Dienstnutzer–Modells sind durch einen Support-Chat nicht erfüllt. Auch wenn eine Aufteilung einzelner Support-Anfragen z.B. in Problemkategorien oder klar einzelnen Usern zugeordnete Problem-ID’s angedacht waren, würde eine Umsetzung trotzdem nicht die simple Input-Output-Ebene verlassen.


Als Resultat dieser Feststellung wird das Konzept fallen gelassen und mit Blick auf die bereits kreierten Szenarien werden neue Überlegungen angestellt.
Ein Webshop mit dem Fokus der Überlegungen darauf, insbesondere Anwendungslogik wie Favoriten oder individualisierte Vorschläge zu implementieren, ist das vorläufige Ergebnis.
Anschließend informiert sich die Gruppe über in Frage kommende Datenbanksysteme für das Erfassen der Produkte und entscheidet sich mit Blick auf die enorme Verbreitung und zahlreichen Möglichkeiten für MongoDb. Simultan zu den geforderten Programmieraufgaben wird nun zunächst eine Anmeldeseite basierend auf nodejs und  expressjs entwickelt, die die Benutzerinformationen zunächst als json-Dateien speichert, ehe eine weitere Überarbeitung diese Informationen schließlich schon in eigene mongodb-Datenbank auslagert.

-Anmerkung: Im Workshop selber wurde den Studenten ein anderes Datenbanksystem (redis) vorgestellt und vorgeschlagen. In Absprache mit den zuständigen Gruppenbetreuern wird allerdings (hauptsächlich aus dem Grund der größeren Verbreitung, aber auch aufgrund der größeren Vielfalt an Optionen gegenüber redis)  an der Auswahl mongodb festgehalten-

##Bis 11.05. Erste Überlegungen, Exposé:
Betrachten der Anforderungen und Erstellen erster Szenarien, um Anforderungen ermitteln und zukünftige Evaluierungen möglich zu machen.
Entwickeln eines Konzepts für einen Supportchat einer Website, speziell angepasst auf die zuvor kreierten Szenarien.

