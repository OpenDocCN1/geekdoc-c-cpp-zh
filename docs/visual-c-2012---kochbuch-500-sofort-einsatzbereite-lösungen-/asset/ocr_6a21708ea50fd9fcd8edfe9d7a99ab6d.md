```
EndElement Vorwahl
EndElement Telefon
...
```

Wie Sie sehen, wird hier die XML-Struktur auf recht einfache und übersichtliche Weise abgebildet. Die Eigenschaft Depth ist nur als Hilfe vorhanden, damit Sie vor lauter Elementen nicht den Überblick verlieren.

> **HINWEIS:** Ab .NET 2.0 wurden auch diverse Methoden (z.B. `ReadContentAsFloat`, `ReadContentAsDateTime`) zum direkten Einlesen von Datentypen integriert. Damit bleibt Ihnen das nervtötende nachträgliche Konvertieren erspart.

# # R380 XML-Daten mit LINQ to XML einlesen/filtern

Wenn das vorhergehende Beispiel zu kompliziert bzw. zu umständlich war, der sollte sich mit den neuen LINQ to XML-Klassen beschäftigen. Diese bieten einen wesentlich einfacheren Zugriff auf die gewünschten Informationen als die bisherigen Technologien.

Unser Beispielprogramm soll die Telefondaten aus dem vorhergehenden Rezept R379 mit Hilfe des XElement-Objekts verarbeiten. Folgende Lösungen werden wir implementieren:

+   - alle Elemente anzeigen,
+   - nur die Orte anzeigen,
+   - die ersten 100 Orte auswählen,
+   - alle Orte mit "B" auswählen.

Sie werden sehen, dass Sie mit LINQ to XML diese Aufgaben auf recht intuitive Weise lösen können, da die gleichen Methoden wie bei normalen Auflistungen verwendet werden.

# ## Oberfläche

Ein Formular, vier Buttons und eine ListBox (siehe Laufzeitansicht):

![](bbox=[0.12, 0.74, 0.65, 0.91])