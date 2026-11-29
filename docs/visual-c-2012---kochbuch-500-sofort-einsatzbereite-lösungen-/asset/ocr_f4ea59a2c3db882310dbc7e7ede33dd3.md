| ProductID | ProductName | SupplierID | CategoryID | QuantityPerUnit | UnitPrice | UnitsInStock | UnitsOnOrder |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Chai | 1 | 1 | 10 boxes x 20 bags | 18.0000 | 39 | 0 |
| 2 | Chang | 1 | 1 | 24 - 12 o bottles | 19.0000 | 17 | 40 |
| 3 | Aniseed Syrup | 1 | 2 | 12 - 550 ml bottles | 10.0000 | 13 | 70 |
| 4 | Chef Anton's Cajun Seasoning | 2 | 2 | 48 - 6 oz jars | 22.0000 | 53 | 0 |
| 5 | Chef Anton's Gumbo Mix | 2 | 2 | 36 boxes | 21.3500 | 0 | 0 |
| 6 | Grandma's Boysenberry Spread | 3 | 2 | 12 - 8 oz jars | 25.0000 | 120 | 0 |
| 7 | Uncle Bob's Organic Dried Pears | 3 | 7 | 12 - 1 lb pkgs. | 30.0000 | 15 | 0 |
| 8 | Northwoods Cranberry Sauce | 3 | 2 | 12 - 12 oz jars | 40.0000 | 6 | 0 |
| 9 | Mishi Kobe Niku | 4 | 6 | 18 - 500 g pkgs. | 97.0000 | 29 | 0 |
| 10 | Ikura | 4 | 8 | 12 - 200 ml jars | 31.0000 | 31 | 0 |
| 11 | Queso Cabrales | 5 | 4 | 1 kg pkg. | 21.0000 | 22 | 30 |
| 12 | Queso Manchego La Pastora | 5 | 4 | 10 - 500 g pkgs. | 38.0000 | 86 | 0 |

# Bemerkung

So weit – so gut, der Abruf von Tabellendaten als "Futter" für Listboxen, Datengetter etc. dürfte nach obiger Anleitung kein Problem mehr darstellen. Das Zurückschreiben, Hinzufügen, Editieren und Löschen der Daten erfordert allerdings einen recht hohen Aufwand, auch hier müssen Sie für jede Operation eine entsprechende Methode erzeugen, die wiederum asynchron ausgeführt wird. Sie merken sicher, dass der Entwicklungsaufwand in diesem Fall schnell recht umfangreich werden kann.

# R138 Die WCF Data Services nutzen

Wie Sie im vorhergehenden Rezept sicher schon bemerkt haben, wächst der Aufwand für eine funktionierende Anwendung mit Webdiensten recht schnell an, müssen Sie doch jede Tabelle einzeln übertragen (Silverlight unterstützt keine DataSets) und Änderungen mühsam mit extra Methoden zurückschreiben.

Diesem Missstand sollen die WCF Data Services abhelfen.

> HINWEIS: Auf die Grundlagen wollen wir an dieser Stelle nicht eingehen, siehe dazu unser Buch [Datenbankprogrammierung mit Visual C# 2012].

Auch in diesem Rezept nutzen wir ein bereits erstelltes Silverlight-Projekt mit dazugehörigem ASP.NET-Anwendungsprojekt als Ausgangsbasis.