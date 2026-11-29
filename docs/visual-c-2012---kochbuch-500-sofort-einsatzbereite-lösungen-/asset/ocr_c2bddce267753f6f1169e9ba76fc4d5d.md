# Bemerkungen

+   Natürlich wäre es auch möglich, den Druckvorgang bzw. die Druckvorschau direkt aus C# heraus zu starten. Wir haben uns jedoch für das "Dazwischenschalten" eines Access-Formulars entschieden, um den Quellcode überschaubarer zu halten.

+   Auf die gleiche Weise wie hier für ein Access-Formular demonstriert, lassen sich auch alle anderen Access-Objekte (Tabellen, Berichte, Abfragen, Module) von einer beliebigen .NET-Anwendung aus über Automation quasi "fernsteuern".

# R196 Ein Managed Add-In programmieren und einbinden

Sie möchten mit MS Access einige Funktionen realisieren, die mit dem boardeigenen VBA nicht realisierbar sind. Spontan fallen uns da vor allem Webdienste, Remoting, Windows Forms, WPF etc. ein.

Einen direkten Weg für den Zugriff auf obige Funktionen gibt es nicht, aber eine kleine und recht effiziente Hintertür haben die Microsoft-Entwickler offen gelassen. Die Rede ist von der Möglichkeit, Managed Add-Ins in Microsoft Access zu integrieren, die Sie zum Beispiel in C# oder VB programmieren können.

HINWEIS: Diese Add-Ins können Sie nur mit Visual Studio 2010 erstellen. In Visual Studio 2012 ist die entsprechende Unterstützung nicht mehr vorhanden.

Visual Studio 2010 bietet zu diesem Zweck den Projekttyp Gemeinsames Add-In an. Sie müssen "nur noch" eine geeignete Schnittstelle zwischen der Access-Anwendung und dem Add-In schaffen. Wer jetzt befürchtet, sich mit Unmengen an Deklarationen etc. herumschlagen zu müssen, der sei beruhigt, diese Arbeit wird von einem Assistenten weitgehend erledigt, es bleibt wirklich nur die reine Schnittstelle übrig.

Doch welche Form der Interaktion zwischen Access-Anwendung und Add-In ist überhaupt möglich? Eigentlich gibt es da kaum Einschränkungen, nach der Übergabe einer Referenz können Sie zum Beispiel auf

+   die Anwendung (per Application-Objekt),

+   geöffnete Formulare und Berichte (per Me-Referenz),

+   Steuerelemente (Eigenschaften, Methoden, Ereignisse)

zugreifen.

Ein kleines Beispielprogramm soll das Zusammenspiel demonstrieren. Dazu werden wir per Add-In zwei Methoden bereitstellen, eine Access-Schaltfläche konfigurieren und ein .NET-Formular zur Konfiguration eines Access-Kombinationsfeldes anzeigen. Doch der Reihe nach.