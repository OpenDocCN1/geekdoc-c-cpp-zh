# Test

![](bbox=[0.11, 0.16, 0.5, 0.37])

# Bemerkungen

+   In unserem Beispiel wird die Abfrage query1 ein zweites Mal verwendet, nachdem sie erstmalig ausgeführt wurde. Dies ist möglich, da die Abfrage selbst die eigentlichen Ergebnisse nicht speichert.

+   Das Beispiel soll vor allem das LINQ-Prinzip verdeutlichen, denn für die praktische Ausführung von Mustervergleichsoperationen wird man besser die Regex-Klasse verwenden.

# R39 Duplikate aus einer Liste oder einem Array entfernen

Im folgenden Beispiel werden wir aus einer generischen Liste<CPerson> mehrfach vorkommende Einträge löschen. Wir verwenden dazu eine benutzerdefinierte Implementierung des IEqualityComparer-Interface, welche der List.Distinct-Methode übergeben wird.

Die Realisierung der LINQ-Abfrage erfolgt in zwei Varianten:

+   verzögerte Ausführung beim Iterieren über die Ergebnismenge mittels foreach-Schleife,

+   unverzögerte Ausführung durch Anwendung der Konvertierungsmethode ToArray.

# Oberfläche

Ein Formular, eine ListBox und zwei Buttons (siehe Laufzeitansicht).