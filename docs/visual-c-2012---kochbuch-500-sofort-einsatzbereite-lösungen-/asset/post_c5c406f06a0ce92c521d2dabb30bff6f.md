
```csharp
{
    for (int i = 0; i < ListView1.SelectedItems.Count; i++)
    {
        ListViewItem lvi = ListView1.SelectedItems[i];
        ListView1.Items.Remove(lvi);
    }
}
```

Gesamten Inhalt der ListView löschen:

```csharp
private void button4_Click(object sender, EventArgs e)
{
    ListView1.Clear();
}
```

Weil die Clear-Methode auch die Spalten zerstört, ist die komplette ListView-Spaltenstruktur erneut aufzubauen:

```csharp
InitUI();
}
```

## Test

Nach Programmstart nehmen Sie zunächst in den TextBoxen einige Einträge vor, die Sie jeweils über die Schaltfläche Eintrag hinzufügen in die ListView befördern.

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1080_0.png)

## Ergänzung

Wenn Sie die Eigenschaft `CheckBoxes` der `ListView` auf `True` setzen, kann jede Zeile mit einem Häkchen markiert werden.

| Name | Vorname | Adresse |
| :--- | :--- | :--- |
| ☑ Müller | Maxheim | 24589 Memmingen |
| ☑ Sorglos | Segelstadt | 08152 Sondershausen |
| ☐ Tonne | Tobalt | 12345 Kläpsburg |
| ☐ Wagner | Wahrnfried | 21907 Großreifterbach |

Ein Löschen der markierten Zeilen wäre dann z.B. möglich mit:

```csharp
for (int i = 0; i < listView1.Items.Count; i++)
{
    ListViewItem lvi = listView1.Items[i];
    if (lvi.Checked) listView1.Items.Remove(lvi);
}
```

Leider unterstützt die `ListView` keine echten Datenbindung, sodass die Realisierung der Datenpersistenz mittels `DataSet`/`DataBank` auf einfache Weise nicht möglich ist. Siehe dazu

- ► R93 Eine ListView mit dem Inhalt eines DataSets füllen

## R362 Den Verzeichnisinhalt in einer ListView anzeigen

Dieses Rezept demonstriert, wie gut man die `ListView` für die tabellarische Anzeige von Informationen einsetzen kann. Konkret geht es um die Anzeige von Informationen über alle Unterverzeichnisse und Dateien, die sich in einem bestimmten Verzeichnis (hier das Anwendungsverzeichnis) befinden.

### Oberfläche

Auf dem Startformular `Form1` finden eine `ListView` (`View = Details`), eine `TextBox` (`Read-Only = True`, `MultiLine = True`) und eine `ListBox` ihren Platz (siehe Laufzeitansicht).

### Quellcode

```csharp
...
using System.IO;

public partial class Form1 : Form
{
```

```csharp
public Form1()
{
    InitializeComponent();
}
```

Der Aufruf der Anzeigeroutine erfolgt im Konstruktor von Form1:

```csharp
showListView();
}
```

Die Hauptroutine showListView formatiert die ListView, durchsucht das aktuelle Verzeichnis nach Unterverzeichnissen und Dateien und zeigt diese an:

```csharp
private void showListView()
{
    ImageList imageList1 = new ImageList();
    try
    {
        imageList1.Images.Add(Bitmap.FromFile(".\\Bilder\\File.gif"));
        imageList1.Images.Add(Bitmap.FromFile(".\\Bilder\\Folder.gif"));
    }
    catch (FileNotFoundException)
    {
    }
    listView1.SmallImageList = imageList1;
```

Nun wollen wir vier Spalten hinzufügen, doch zunächst ermitteln wir die Schriftgröße:

```csharp
    int ftsSize = Convert.ToInt32(listView1.Font.SizeInPoints);
```

Da wir jetzt die Fontgröße kennen, können wir die Breite der einzelnen Spalten einigermaßen genau festlegen:

```csharp
    listView1.Columns.Add("Name", 30 * ftsSize, HorizontalAlignment.Left);
    listView1.Columns.Add("Größe", 8 * ftsSize, HorizontalAlignment.Right);
    listView1.Columns.Add("Typ", 10 * ftsSize, HorizontalAlignment.Left);
    listView1.Columns.Add("Geändert am", 15 * ftsSize, HorizontalAlignment.Left);
```

Aktuelles Verzeichnis ermitteln und in der TextBox anzeigen:

```csharp
    string currDir = Directory.GetCurrentDirectory();
    label1.Text = currDir;
```

Referenz auf einen Eintrag (Zeile) der ListView:

```csharp
    ListViewItem lvi;
```

Alle enthaltenen Unterverzeichnisse ermitteln:

```csharp
    string[] dirs = Directory.GetDirectories(currDir);
    int len = dirs.Length;
    for (int i = 0; i < len; i++)
    {
        lvi = new ListViewItem(Path.GetFileName(dirs[i]), 1);
        lvi.SubItems.Add("");
        lvi.SubItems.Add("Verzeichnis");
        lvi.SubItems.Add(Directory.GetLastAccessTime(dirs[i]).ToString());
        listView1.Items.Add(lvi);
    }
```

Alle enthaltenen Dateien ermitteln:

```csharp
    string[] files = Directory.GetFiles(currDir);
    len = files.Length;
    for (int i = 0; i < len; i++)
    {
        lvi = new ListViewItem(Path.GetFileName(files[i]), 0);
        FileInfo fi = new FileInfo(files[i]);
        lvi.SubItems.Add(Convert.ToString(fi.Length));
        lvi.SubItems.Add("Datei");
        lvi.SubItems.Add(fi.LastWriteTime(files[i]).ToString());
        listView1.Items.Add(lvi);
    }
}
```

Wenn wir mit der Maus eine oder mehrere Zeile(n) der ListView markieren, werden die Namen der selektierten Verzeichnisse und Dateien in der ListBox angezeigt:

```csharp
private void listView_SelectedIndexChanged(object sender, EventArgs e)
{
    listBox1.Items.Clear();
    ListView.SelectedListViewItemCollection selectedItems = listView1.SelectedItems;
    for (int i = 0; i < selectedItems.Count; i++)
    {
    listBox1.Items.Add(selectedItems[i].Text);
    }
}
```

## Test

Unmittelbar nach Programmstart wird der Inhalt des aktuellen Verzeichnisses angezeigt. Sie können einen oder (bei gedrückt gehaltener Strg-Taste) auch mehrere Einträge selektieren, die dann sofort in der ListBox (unten rechts) erscheinen.

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1084_0.png)

## R363 Einen Verzeichnisbaum in eine TreeView einlesen

Sie möchten eine ähnliche Funktionalität wie im Windows-Explorer bereitstellen! Nichts ist dazu besser geeignet als das TreeView-Control! Das rekursive Durchsuchen des Dateisystems ist allerdings ziemlich zeitaufwändig, sodass es recht lange dauern kann, bis der Verzeichnisbaum vollständig aufgebaut ist.

Das vorliegende Rezept nutzt das Ereignis BeforeExpand der TreeView, um die benötigten Verzeichnisinformationen zur Laufzeit erst dann zu ermitteln, wenn sie tatsächlich benötigt werden, was allerhand Zeit sparen kann.

### Oberfläche

Auf dem Startformular Form1 platzieren Sie links eine TreeView und rechts eine ListBox.

### Quellcode

```csharp
using System.IO;

public partial class Form1 : Form
{
    protected override void OnLoad(EventArgs e)
    {
        TreeNode rootNode = new TreeNode("C:\\"); // Wurzelknoten erzeugen
        treeView1.Nodes.Add(rootNode);
        addChildNodes(rootNode); // untergeordnete Ebene füllen und
        treeView1.Nodes[0].Expand(); // ... expandieren
    }
}
base.OnLoad(e);
```

Die Hauptarbeit erledigt die Methode `addChildNodes`, welcher als Parameter ein Knoten (`dirNode`) übergeben wird. Im Ergebnis werden alle Knoten der untergeordneten Verzeichnisebene hinzugefügt:

```csharp
private void addChildNodes(TreeNode dirNode)
{
    DirectoryInfo dir = new DirectoryInfo(dirNode.FullPath);
    try
{
```

### Alle Unterverzeichnisse durchlaufen:

```csharp
foreach (DirectoryInfo dirItem in dir.GetDirectories())
```

### Einen Child-Knoten für jedes Unterverzeichnis hinzufügen:

```csharp
TreeNode newNode = new TreeNode(dirItem.Name);
dirNode.Nodes.Add(newNode);
```

Jeder Child-Knoten erhält selbst wiederum einen einzelnen Child-Knoten, der mit einem Platzhalterzeichen (*) gekennzeichnet ist:

```csharp
newNode.Nodes.Add("*");
}
}
catch (UnauthorizedAccessException err)
{
    MessageBox.Show(err.ToString());
}
}
```

### Ein Knoten wurde expandiert (aber die untergeordnete Ebene noch nicht gezeichnet):

```csharp
private void treeView_BeforeExpand(object sender, TreeViewCancelEventArgs e)
{
```

Falls es sich beim ersten Child-Knoten um einen Platzhalterknoten handelt, wird dieser gelöscht und die Verzeichnisebene neu erstellt:

```csharp
if (e.Node.Nodes[0].Text == "*")
{
    treeView1.BeginUpdate(); // erneutes Zeichnen deaktivieren
    e.Node.Nodes.Clear(); // Platzhalterknoten löschen
    addChildNodes(e.Node); // alle untergeordneten Knoten hinzufügen
    treeView1.EndUpdate(); // erneutes Zeichnen aktivieren
}
```

### Die Knoten-Auswahl wurde durch den Anwender geändert:

```csharp
private void treeView_AfterSelect(object sender, TreeViewEventArgs e)
{
```
