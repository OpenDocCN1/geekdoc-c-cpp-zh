# # Test

Stellen Sie in der *ComboBox* zuerst die Spalte ein, in der Sie suchen möchten. Geben Sie dann in die *TextBox* ein oder mehrere Zeichen für die Anfangsbuchstaben des Suchbegriffs ein und beenden Sie die Eingabe mit der *Enter*-Taste.

![](bbox=[0.121, 0.222, 0.712, 0.542])

> > HINWEIS: Wenn Sie einen leeren Suchbegriff eingeben, wird wieder die komplette Tabelle angezeigt.

# ## R421 Zwischen DataTable und DataReader umwandeln

ADO.NET bietet auch die Möglichkeit, auf direktem Weg den Inhalt einer *DataTable* bzw. eines *DataSets* in einen *DataReader* zu laden und umgekehrt. Unser Testprogramm demonstriert dies am Beispiel der “Customers”-Tabelle der *Northwind*-Datenbank des SQL Servers.

# ### Oberfläche

Auf dem Startformular *Form1* platzieren wir eine *ListBox*, ein *DataGridView* und zwei *Buttons* (siehe Laufzeitabbildung).