# # Bemerkungen

+   - Webdienste sind Klassen, deren Methoden Sie über das Internet aufrufen können, so als wären diese Klassen auf Ihrem Rechner installiert.
+   - Ein Webdienst hat keine eigene Oberfläche.
+   - Dank SOAP sind Webdienste in der Lage, nicht nur einfache Datentypen zu übermitteln, sondern auch komplette Objekte und Arrays.
+   - Im Unterschied zu einer ASP.NET-Anwendung werden keine HTML-Seiten zurückgegeben, sondern in einem XML-Dokument verpackte Daten und Objekte. Damit kann jede XML-fähige Anwendung – unabhängig von Betriebssystem oder Programmiersprache – den Web-Service verwenden.

# # R479 Einen Webdienst-Client erstellen

In diesem Rezept wollen wir auf den in
▶ R478 Einen XML-Webdienst programmieren
erstellen Web-Service mit einem Windows-Client zuzugreifen, der neben der Darstellung der Server-Verzeichnis-/Dateistruktur auch einige rudimentäre Bearbeitungsfunktionen bereitstellt (Upload, Download).
Mehr zu den allgemeinen Grundlagen (TreeView, Dateifunktionen) finden Sie im Rezept
▶ R363 Einen Verzeichnisbaum in eine TreeView einlesen
das die gleiche Aufgabenstellung ohne Webservice realisiert'.

# # Oberfläche

Erstellen Sie zunächst ein neues Windows Forms-Projekt und fügen Sie in Form1 neben einer TreeView eine ListBox sowie drei Buttons ein (siehe Laufzeitansicht). Zusätzlich nutzen Sie noch einen OpenFileDialog und einen SaveFileDialog zur Auswahl von Dateinamen.
Im folgenden Schritt müssen wir zunächst den Zugriff auf den Webservice realisieren. Dazu binden wir einen Webverweis ein (im Projektmappen-Explorer klicken Sie mit der rechten Maustaste auf Verweise und wählen im Kontextmenü den Eintrag Webverweis hinzufügen).
Es erscheint das Dialogfeld Webbrowser hinzufügen. Geben Sie ganz oben als Adresse die URL Ihres WebService2 ein: http://localhost:50419/Server/FileCommander.asmx und vergessen Sie das abschließende Bestätigen mit der Eingabetaste nicht.