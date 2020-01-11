# Backend

## Recherche zur Datenbankwahl

### Vorteile einer MongoDB

Eine MongoDB bietet unter anderem den Vortei, dass sie auf ein dynamisches Schema ausgelegt ist, welches sich neuen Daten flexibel anpassen kann. MongoDB speichert diese Daten in Collections. Jede Collection enthält Dokumente mit einer ähnlichen Struktur, welche unter sich auch eine unterschiedliche Anzahl von Feldern besitzen können.
Aufgrund dieses Schemas ist es sehr leicht die Datenstruktur auch nach der Inbetriebnahme des Systems noch oft zu ändern.
Des weiteren lässt sich eine MongoDB frei nach oben skalieren, die Datenbank könnte sogar von einem Mehrrechner-System betrieben werden, sollte dies nötig werden. Dies ist vorallem im Big Data bereich von großem Vorteil.

### Vorteile eines RDBMS

RDBMS wie zum Beispiel MySQL und Oracle sind bewährte und weit verbreitete Lösungen für Datenstrukturen, welche sich im Nachhinein nicht großartig verändern. Ebenfalls von Vorteil ist die starke Abfragesprache(Queries) der RDBMS, welche, natürlich je nach komplexität der Anfrage und Datenbestand, zuverlässig und schnell die benötigten Informationen liefern.
Ein weiterer persönlicher Vorteil unseres Teams von RDBMS ist die vorhandene Erfahrung in der Arbeit mit diesen.

### Fazit

Die größten Vorteile einer NoSQL Datenbank, wie zum Beispiel MongoDB lassen sich in unserem Projekt nicht nutzen, da wir eine bekannte, sich nach Fertigstellung des Projektes nicht mehr großartig verändernde Datenstruktur ausgearbeitet haben. Des Weiteren wird die Menge an Daten nach der Einführungsphase ebenfalls stabil bleiben und nicht höher skaliert oder gar auf ein Mehr-Rechner-System skaliert werden. 
Auf Grunde dessen scheint eine Relationale Datenbank die geeignetere Wahl zu sein.
