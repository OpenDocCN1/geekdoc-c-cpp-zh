# # Test

Nach Programmstart klicken Sie die *Anzeigen*-Schaltfläche, anschließend können Sie im Daten-gitter Datensätze editieren, hinzufügen oder löschen. Eine fehlerhafte Eingabe der MWSt ist ausge-schlossen. Die vorgenommenen Änderungen werden mittels *Speichern*-Schaltfläche in die Daten-bank geschrieben.

![](bbox=[0.12, 0.24, 0.76, 0.49])

# ## R414 Auf eine einzelne Zeile im DataGridView zugreifen

Es kommt häufig vor, dass man die im DataGridView angezeigten Datensätze nicht nur betrachten möchte, sondern dass auch gezielt auf bestimmte Werte zugegriffen bzw. nach diesen gesucht werden soll. Das vorliegende Rezept demonstriert dazu verschiedene Varianten. Grundlage ist die Tabelle Produkte der Datenbank Test.mdb, siehe dazu

+   ▶ R413 Das DataGridView mit ComboBoxen ausrüsten

# ### Oberfläche

Neben dem DataGridView werden noch diverse andere Controls (Label, Button, CheckBox, Radio-Button, GroupBox) für die Testoberfläche benötigt (siehe Laufzeitansicht).

# ### Quellcode

```
using System.Data.OleDb;

public partial class Form1 : Form
{
   ...
}
```

Auf die Wiedergabe des Codes für das Laden der Daten aus der Datenbank und das Formatieren der Spalten des Datengitters verzichten wir hier.