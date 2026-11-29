# ## Ergänzung

Wenn Sie die Eigenschaft `CheckBoxes` der `ListView` auf `True` setzen, kann jede Zeile mit einem Häkchen markiert werden.

| Name | Vorname | Adresse |
| :--- | :--- | :--- |
| ☑ Müller | Maxheim | 24589 Memmingen |
| ☑ Sorglos | Segelstadt | 08152 Sondershausen |
| ☐ Tonne | Tobalt | 12345 Kläpsburg |
| ☐ Wagner | Wahrnfried | 21907 Großreifterbach |

Ein Löschen der markierten Zeilen wäre dann z.B. möglich mit:

```
```csharp
for (int i = 0; i < listView1.Items.Count; i++)
{
    ListViewItem lvi = listView1.Items[i];
    if (lvi.Checked) listView1.Items.Remove(lvi);
}
```
```

Leider unterstützt die `ListView` keine echten Datenbindung, sodass die Realisierung der Datenpersistenz mittels `DataSet`/`DataBank` auf einfache Weise nicht möglich ist. Siehe dazu

+   ► R93 Eine ListView mit dem Inhalt eines DataSets füllen

# ## R362 Den Verzeichnisinhalt in einer ListView anzeigen

Dieses Rezept demonstriert, wie gut man die `ListView` für die tabellarische Anzeige von Informationen einsetzen kann. Konkret geht es um die Anzeige von Informationen über alle Unterverzeichnisse und Dateien, die sich in einem bestimmten Verzeichnis (hier das Anwendungsverzeichnis) befinden.

# ### Oberfläche

Auf dem Startformular `Form1` finden eine `ListView` (`View = Details`), eine `TextBox` (`Read-Only = True`, `MultiLine = True`) und eine `ListBox` ihren Platz (siehe Laufzeitansicht).

# ### Quellcode

```
```csharp
...
using System.IO;

public partial class Form1 : Form
{
```
```