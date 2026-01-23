# Personal-Cloud-TCG-Database
Bisherige Funktion 

-Karten anhand von Kartenid mit mehreren Metadate wie Zustand, Aufbewahrungsort, Sprache, Set... 

Dinge wie Name,Atk... sollten über eine zweite Datenbank aufgerufen werden nur die läuft nicht und ist auch nur ein von Edo Pro(https://github.com/ProjectIgnis) entnommenes .cdb file das eine sqlite Datenbank enthält was nach viel zu vielen Stunden des Versuchens nicht geklapt hat.

Bilder währen auch von Edo Pro und sind in einem Ordner mit Kartenid als Namen gespeichert.

Das letzte akut geplant Feature ist den Aufbewahrungsort als eigene Tabelle zu behnadeln und nur die id in in der aktuellen Tabelle zu speichern. Tabelle existiert und manche Code Teile existieren aktuell wird allerdings nur ein String verwendet.

Das aufrufen der docker-compose sollte 2 container starten mit einer Testkarte in der Datenbank. Kleiner Nachtrag ein Maven install muss wahrscheinlich auch gemacht werden.
