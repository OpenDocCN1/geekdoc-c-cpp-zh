# R452 Berechnungen in GridView-Zellen realisieren

Sicher hat der eine oder andere schon vor dem Problem gestanden, innerhalb einer Tabellenzelle zusätzliche Berechnungen (Summe, Umsatzsteuer etc.) auszuführen.

Die Lösung für diese Aufgabenstellung sollten Sie allerdings nicht im GridView bzw. dessen Ereignissen suchen. Besser Sie lösen das Problem gleich mit Hilfe einer geeigneten Datenbankabfrage (SQL-Aggregat-Funktionen).

Unser Beispielprogramm soll zwei Aufgaben lösen: Berechnung des aktuellen Warenwertes aus Artikelnzahl und Einzelpreis, sowie Berechnung des Verkaufspreises basierend auf dem Eingabewert einer TextBox.

# Oberfläche

Erzeugen Sie zunächst ein datengebundenes GridView, indem Sie die Tabelle Artikel aus dem Server-Explorer in die Entwurfsansicht des Web Forms ziehen. Fügen Sie noch eine TextBox für die Eingabe des prozentualen Aufschlags hinzu. Editieren Sie nachfolgend die Eigenschaft Select-Query von SqlDataSource1:

![](bbox=[0.12, 0.47, 0.88, 0.88])

Wie Sie sehen, lässt sich auch der Wert des Controls recht einfach in die Abfrage einbauen.