# # R194 OpenOffice.org Writer per OLE steuern

Angesichts der reichlich vorhandenen Lösungen zur MS Word-Automatisierung entsteht für manchen Programmierer sicher auch die Frage, wie sich OpenOffice.org Writer, der Freeware-Pendant von Word, automatisieren lässt. Das vorliegende Beispiel soll einen ersten Ansatz aufzeigen.

Leider ist die Programmierung von OpenOffice-Anwendungen per C#/Visual Basic nicht gerade trivial, eine fast schon chaotisch wirkende Programmierschnittstelle macht es dem eingefleischten MS-Programmierer nicht gerade leicht.

Wir wollen Ihnen etwas Arbeit abnehmen und kapseln deshalb einige der wichtigsten Grundfunktionen in einer eigenen Klasse OOWriter.¹ Mit dieser lassen sich dann die Standardaufgaben relativ leicht lösen.

# ## Ärger mit den dynamischen Objekten

Wer sich jetzt, wie die Autoren, voller Elan auf die Umsetzung stürzt, wird sich bald in einem undurchdringlichen Gestrüpp aus Invoke-Aufrufen, Parameterübergaben etc. wiederfinden.

Auch der neue dynamic-Datentyp ist hier keine echte Hilfe (zugewiesene Objekte haben keine der gewünschten Methoden etc.).

Nach diversen Experimenten beim Erstellen der notwendigsten Klassen haben wir die Arbeit abgebrochen und uns einer "echten" dynamischen Programmiersprache zugewandt. Sie ahnen es vielleicht, wir sprechen von Visual Basic. Doch das soll Sie als C#-Programmierer nicht daran hindern, eine mit VB erstellte Library in Ihr Projekt einzubinden, um damit in den Genuss von echtem Late-Binding zu kommen.

> > HINWEIS: Aus diesem Grund wurden Sie sich bitte nicht, dass an dieser Stelle zunächst die VB-Library erstellt und beschrieben wird, bevor wir zu unserer C#-Beispielanwendung kommen.

# ## VB-Library "OOwLib"

*Herzlich willkommen in der Welt der VB-Programmierer!*

# ## Library erstellen

Erstellen Sie trotz VB zunächst ein C#-Windows Forms-Projekt und fügen Sie in die übergeordnete Solution eine "VB-Klassenbibliothek" mit dem Namen OOwLib ein (Kontextmenü Hinzufügen neues Projekt).

¹ Sollte ein Leser den Elan aufbringen, die Klasse wesentlich zu erweitern, sind die Autoren für jede Art von Feedback dankbar.