![](bbox=[0.12, 0.11, 0.88, 0.36])

# # R422 Steuerelemente manuell an ein DataSet binden

Wer ressourcensparend programmieren will, verzichtet bewusst auf ein typisiertes DataSet und bindet stattdessen die Controls zur Laufzeit manuell an ein normales DataSet bzw. eine DataTable. Im vorliegenden Rezept geht es um die Datenbindung einfacher Steuerelemente (Label, TextBox). Dabei erfahren Sie auch, wie man formatierte Ausgaben (Datum, Währung) erzwingen kann.

Datenbasis ist die Person-Tabelle der Nordwind-Datenbank (MS Access), zu welcher wir noch zusätzlich die Spalte Monatsgehalt hinzugefügt haben, um mehrere Datentypen für die formatierte Datenbindung demonstrieren zu können.

# ## Benutzerschnittstelle

Gestalten Sie ein Eingabeformular entsprechend der folgenden Abbildung.

![](bbox=[0.12, 0.67, 0.58, 0.92])