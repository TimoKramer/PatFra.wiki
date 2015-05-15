# Anforderungen an das Projekt
* Gezielte Anwendung von Entwurfsmustern     (ergibt sich sowieso)
* Graphische Benutzeroberfläche
* Konfigurationen aus XML-Datei [XML-Datei Lesen und Schreiben]     (Auflösung, Soundlautstärke, Tastenbelegung)
* Datenbankanbindung zur Speicherung von Daten [JDBC]  (eventuell Leveldaten, Position der Objekte etc.) 
' Parallel agierende Objekte [Threads]    (eventuell Loadingscreen mit Animation und parallel laden der Grafiken usw.)
* Erweiterung zu Multi-User-Anwendung [Netzwerkprogrammierung]

weitere wie Multithreading, verteilte Systeme, graphische Ausgaben (3D) sind wünschenswert      (2d Ausgabe)

## Entwurfsmuster
* EventListener ('PlayerStatsListener')
* Singleton ('PlayerStats')