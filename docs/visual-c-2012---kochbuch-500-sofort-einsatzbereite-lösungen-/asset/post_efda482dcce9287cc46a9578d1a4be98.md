
- Eine zufällige Datei zur Anzeige auswählen 1413
- Eine Datei speichern unter-Dialog anzeigen lassen 1414
- Anwendungseinstellungen in der Web.config sichern 1415

## 18 Reporting Services 1417

- R489 Einen einfachen Bericht entwerfen 1417
- R490 Einen Bericht ohne Assistentenhilfe erstellen 1422
- R491 Im Bericht sortieren 1425
- R492 Im Bericht filtern 1429
- R493 Weitere Tipps & Tricks 1432
  - Trennlinien in Tabellen realisieren 1432
  - Währungsformatierung 1433
  - Datumsformatierung 1433
  - Wechselnde Zeilenfarben zuweisen 1433
  - Anzeige von True und False in Boolean-Feldern vermeiden 1433
  - Anzeige von Nullwerten unterdrücken 1434
  - Abstand zwischen zwei Tabellenspalten vergrößern 1434
  - Die letzten Sekunden besichtigen 1434
  - Nachkommastellen festlegen 1434
  - Werte berechnen und formatieren 1434
  - Weitere Informationen zu den Microsoft Reporting Services 1434

## 19 Komplexbeispiele 1435

- R494 Kleines Textverarbeitungsprogramm 1435
  - MDI-Rahmenfenster 1436
  - MDI-Kindfenster 1436
  - Menüs zusammenführen 1438
  - PopUp-Menü hinzufügen 1440
  - Quellcode für MDI-Hauptfenster 1441
  - Quellcode für MDI-Kindfenster 1443
  - Programmtest 1447
  - Dokumente drucken 1447
  - Bemerkungen zur RichTextBox 1452
- R495 Buchungssystem mit Random Access Datei 1452
  - Klassenübersicht 1452
  - Entwurf der Bedienoberfläche 1453
  - Entwicklung des Geschäftsmodells 1453
  - Programmierung der Bedienoberfläche 1462
  - Programmtest 1464

- R496 Ein einfacher FTP-Client 1466
  - Bedienoberfläche 1466
  - Auflisten des FTP-Verzeichnisses 1467
  - Herunterladen einer Datei per FTP 1468
  - Hochladen einer Datei per FTP 1469
  - Löschen einer Datei im FTP-Verzeichnis 1470
  - Bedienfunktionen 1471
  - Programmtest 1472

- R497 Lösen von linearen Gleichungssystemen 1473
  - Ein wenig Theorie 1474
  - Komponente CTBMatrix 1475
  - Benutzeroberfläche 1477
  - Programmtest 1480

- R498 Rechner für komplexe Zahlen 1482
  - Was sind komplexe Zahlen? 1482
  - Programmierung der Klasse CComplexXN 1484
  - Bedienoberfläche für Testprogramm 1486
  - Quellcode für Testprogramm 1487
  - Programmtest 1489

- R499 Formel-Rechner mit dem CodeDOM 1491
  - Basisversion des Rechners 1492
  - Assembly auf Festplatte speichern 1497
  - Berechnungsergebnisse als Diagramm darstellen 1500

- R500 Einen mehrschichtigen Entwurf praktizieren 1505
  - Die Datenstruktur 1505
  - Die Ereignisdefinition 1507
  - Die Ereignislogik 1509
  - Das User-Interface 1511
  - Die Datenpersistenz 1514
  - Die Verwaltung des Pattern 1515
  - Test und Diskussion 1517
  - Ein zweiter Observer 1519
  - Zusammenfassung 1519

- Index 1521

## Vorwort

Liebe Leserin, lieber Leser,
hat ein "Kochbuch" im Internet-Zeitalter überhaupt noch eine Chance, wo man doch über Suchmaschinen auf (fast) jede Frage dutzende von Lösungen gratis frei Haus erhält?

Die Antwort ist heute, mehr denn je, ein eindeutiges Ja. Gerade in der ausufernden Flut von Lösungen, die über das Internet abrufbar sind, liegt ein gravierendes Problem: Es wird immer schwieriger, die Spreu vom Weizen zu trennen.

Vielleicht halten Sie gerade deshalb die fünfte Auflage unseres erstmalig 2003 erschienenen Visual C#-Kochbuchs in den Händen. Gegenüber dem Vorgängertitel zur Version 2010 wurde es komplett überarbeitet, von verstaubten Inhalten befreit und um zahlreiche neue Rezepte ergänzt, die sich zum großen Teil auf die Neuerungen der Version 2012 (WinRT-Programmierung) beziehen.

Eingeflossen sind weiterhin die kritischen Hinweise unserer Leser zu unseren bisher veröffentlichten C#-Büchern, die Erfahrungen von Lehrgängen und Workshops, und last but not least, die gesammelten Erkenntnisse unserer eigenen Programmieraktivität.

HINWEIS: Simple Rezepte, wie "Eine Variable deklarieren" etc. werden Sie hier nicht finden, denn derartig elementare Beispiele sind Gegenstand einführender Literatur. Hier verweisen wir Sie auf unser im gleichen Verlag erschienenes Buch "Visual C# 2012 – Grundlagen und Profiwissen".

Bis auf wenige Ausnahmen sind alle Rezepte lauffähige Programme mit eigener Bedienoberfläche, die sofortiges Ausprobieren und eigene Experimente mit "Aha-Effekt" ermöglichen, wobei sich der inhaltliche Bogen vom einfachen Tipp & Trick für den Einsteiger bis hin zur komplexen Profi-Applikation spannt.

Wenn es um Rezepte geht, bei denen die Sprache C# und nicht die Programmoberfläche im Vordergrund steht, verwenden wir als Testumgebung vorrangig eine Windows Forms-Anwendung, bei neueren Rezepten aber auch eine WPF-Anwendung.

## Zum Buch-Inhalt

Wie immer haben wir uns auch in diesem Buch bemüht, nur qualitativ hochwertige Lernbeispiele und Problemlösungen zu bringen, ohne dabei das zu wiederholen, was Ihnen die zu Visual C# 2012 bzw. Visual Studio 2012 allgemein verfügbaren Quellen ohnehin schon bieten.

Die mehr als 500 Rezepte des Kochbuchs sind in 19 Themengruppen übersichtlich angeordnet und mit treffsicheren Titeln ausgestattet. Der Index sollte ein Übriges dazu beitragen, schnell an die gewünschten Informationen zu kommen.

- Kapitel 1 ist speziell für den Programmier-Einsteiger gedacht. Es enthält einen kleinen Crashkurs, in welchem in mehreren sorgfältig aufeinander abgestimmten Rezepten wichtige Grundlagen der Sprache C# allgemeinverständlich erläutert werden.

- Kapitel 2 widmet sich speziellen Features der Sprache C#, wie z.B. Stringverarbeitung, Parameterübergabe, Delegates und LINQ sowie deren Anwendungen bei verschiedensten Problemstellungen (mathematische Berechnungen, Datum/Zeit, Sortieren, Suchen ...).

- Kapitel 3 enthält verschiedene Rezepte zu den Grundlagen der objektorientierten Programmierung und zur Komponententwicklung.

- Kapitel 4 enthält Rezepte zur optimalen Programmierung von Windows Forms Oberflächen und befasst sich mit den Besonderheiten der wichtigsten Steuerelemente.

- Kapitel 5 bezieht sich auf Rezepte zur WPF-Technologie, dem langfristigen Nachfolger der Windows Forms.

- Kapitel 6 widmet sich den Silverlight-Anwendungen.

- Kapitel 7 enthält zahlreiche Rezepte zu den unter Visual Studio 2012 neu eingeführten Windows Store Apps.

- Kapitel 8 befasst sich mit diversen Hardware- und Programmier-Schnittstellen.

- Kapitel 9 enthält eine Sammlung von Rezepten für den Zugriff auf wichtige Funktionen des Windows-Betriebssystems.

- Kapitel 10 kapselt ein Sammelsurium von Rezepten zu Themen, die sich in keines der anderen Kapitel sinnvoll einordnen lassen, z.B. Setup-Projekte.

Die folgenden Kapitel sind aus Umfangsgründen nicht im gedruckten Teil des Buchs untergebracht, sie sind nur im E-Book enthalten.

- Kapitel 11 umfasst eine unterhaltsame Serie von aufeinander abgestimmten Beispielen, die bis in die gehobenen Regionen der OOP führen (Microsoft Event Pattern!).

- Kapitel 12 enthält zahlreiche Rezepte zu den verschiedensten Problemen, wie sie bei der Grafikprogrammierung auftreten.

- Kapitel 13 ist dem Problemkreis Drucken/Druckeransteuerung gewidmet, wie er immer wieder Gesprächstoff in Entwickler-Foren ist.
