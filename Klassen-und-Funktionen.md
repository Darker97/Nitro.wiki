## AppDelegate:
Standart Klasse. Es wurden an dieser Klasse keine Änderungen vorgenommen

***
## DatenLader
Diese Klasse enthält alle Funktionen welche sich mit dem Laden und der Auswertung von Daten befasst. 
* `func ladeDatenAusTxt:` standart Datenlader. bekommt einen Namen der Datei in Form eines Strings und gibt den Inhalt der Datei als String zurück
* `func ladeUniInfos` lädt das File UniInfo.json, lädt den Inhal in "VerarbeiteUniInfos" und gibt den Inhalt des Json als [Item] zurück
* `struct Item:` Json-DatenStructur für die Uni Informationen
* `func Verarbeite UniInfos:` erhält String im json Format und gibt die entsprechenden Elemente, codiert als Item zurück.
* `func ladeEinstellungen:` Lädt alle gespeicherten Einstellungen aus einem json file - TODO
* `func NotenLaden:` Lädt alle Noten - TODO
      
***
## Einstellungen
Diese Klasse enthält alle Funktionen und Elemente der View "Einstellungen"

***
## HardCodedVar
Eine Einfache Speicher Klasse. Alle Variablen die wir über die gesammte App hinweg abrufen wollen (Einstellungen, Daten, usw.) werden hier abgelegt.
ACHTUNG: Bei jedem Auruf der Klasse wird nur eine Instanz der Klasse aufgerufen und verändert. Daher speichern wir unsere Instanz und rufen diese immer wieder auf, gespeichert unter dem Namen "main"

***
## InfoAuflistung
Diese Klasse enthält alle Funktionen für die Tabelle der View "InfoAuflistung"

Der Inhlt der Informationen wird im Array "Infos" als String gespeichert.
wenn weitere Infos angefordert werdern wird die nummer der gedrückten Celle in der HardCodedVar als int "cell" gespeichert.

***
## InfoAusgabe
Diese Klasse enthält alle Funktionen für die view "InfoAusgabe"
Sehr einfach gehalten stellt diese Klasse nur die Informationen aus dem Info Array an der Stelle "cell" aus der HardCodedVar in einer TextView dar. 

***
## LaunchController
Der LaunchController enthält alle Funktionen für unseren LaunchScreen.
* `func toDoStuff:` Laden aller Daten die wir zu Beginn laden wollen
* `func viewWillAppear` bereitet die Animation vor
* `func viewDidAppear` Führt die Animation durch und leitet ins Menü weiter

***
## LoginScreen
Macht noch nichts ._.

***
## Map
Enthält alle Funktionen für unsere Uni Karte. Die entsprechenden Marker sollen aus der Karte.json nachgeladen werden.
* `func prepareMap` bereitet unsere Karte vor und fügt die Punkte (Annotations) aus der json hinzu

***
## Mensa
Macht noch nichts, soll aber die Daten die wir von der MensaSeite ziehen darstellen

***
## Places
Eine Structur für unsere Map Plätze

***
## Scrapper
Diese Klasse Lädt alle zusätzlichen Daten aus dem Internett nach.
* `func MensaData` Lädt den Inhat der Website als html Document
* `func parseHTML` bekommt den Code der Mena Website als html, durchsucht den String nach Informationen und speichert das Ergebnis in der HardCodedVar
* `func RSSLoader` Lädt die daten aus dem RSS-Feed der HS - TODO
* `func DatenDerWebsite` Lädt zusätzliche Daten, wie Neuigkeiten von der HS-Website

***
## Sicherheits_Abfrage
enthält alle Elemente und Funtionen der Sicherheitsabfrage
* `func scanPressed` startet die NFC Abfrage
* `func readerSession` falls das NFC Auslesen fehl schlägt
* `func readerSession` empfängt die Payload der NFC Abfrage, vergleicht Sie mit dem gespeicherten Key und wertet das Ergebnsi aus. 
* `func TouchIDButton` startet die Abfrage der TouchID und wertet das Ergebnis aus
* `func anmeldeButton` prüft ob die AnmeldeDaten korrekt waren (Noch nicht implementiert)
* `func testErfolgreich` war die Abfrage positiv, leiten wir zur nächsten View weiter

***
## ViewController
Klasse für das Hauptmenü
Hat noch keinen Inhalt