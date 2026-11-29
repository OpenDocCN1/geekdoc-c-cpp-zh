
public class FileCommander : System.Web.Services.WebService
{
    public FileCommander()
    {
        //InitializeComponent();
    }
}

Eine neue Web-Methode, mit der alle Verzeichnisnamen eines Pfades übertragen werden (String-Array):

```csharp
[WebMethod]
public string[] GetDirectories(string path)
{
    DirectoryInfo[] dirs = (new DirectoryInfo(path)).GetDirectories();
    string[] ret = new string[dirs.Length];
    for (int i = 0; i < dirs.Length; i++)
        ret[i] = dirs[i].Name;
    return ret;
}
```

HINWEIS: Um eine Funktion als Webdienst zu spezifizieren, muss das Attribut [WebMethod] vorangestellt werden!

Auslesen aller Dateinamen:

```csharp
[WebMethod]
public string[] GetFiles(string path)
{
    FileInfo[] files = (new DirectoryInfo(path)).GetFiles();
    string[] ret = new string[files.Length];
    for (int i = 0; i < files.Length; i++)
        ret[i] = files[i].Name;
    return ret;
}
```

Per Web-Methode eine Datei auf dem Server löschen:

```csharp
[WebMethod]
public bool DeleteFile(string name)
{
    try
    {
        File.Delete(name);
        return true;
    }
    catch (Exception)
    {
        return false;
    }
}
```

HINWEIS: Die Fehlerbehandlung ist unbedingt erforderlich, der Webdienst wird im Normalfall mit den Rechten des Nutzers IIS APPPOOL\DefaultAppPool ausgeführt.

Eine neue Datei auf dem Server erstellen, wir übergeben den Dateinamen und ein Byte-Array mit den Dateidaten:

```csharp
[WebMethod]
public bool UploadFile(string saveas, byte[] data)
{
    try
    {
```

Dank File-Klasse ist das Erstellen der Datei ein Kinderspiel:

```csharp
File.WriteAllBytes(saveas, data);
return true;
}
catch (Exception)
{
    return false;
}
}
```

HINWEIS: Byte-Arrays sind in all jenen Fällen zu bevorzugen, bei denen kein geeigneter Datentyp (DataSet, String etc.) zur Verfügung steht, bzw. die Klasse nicht serialisierbar ist (kein Standardkonstruktor).

Noch den Download implementieren:

```csharp
[WebMethod]
public byte[] DownloadFile(string name)
{
    try
    {
```

Auch hier ist uns die File-Klasse behilflich:

```csharp
return File.ReadAllBytes(name);
}
catch (Exception)
{
    return null;
}
}
}
```

HINWEIS: Wie Sie sehen, sind die Änderungen im Quellcode gegenüber einer üblichen Windows Forms-Anwendung minimal, obige Methoden könnten auch in einer ganz normalen lokalen Klasse zur Anwendung kommen.

## Test

Um den Webdienst zu testen, drücken Sie die F5-Taste. Als Antwort stellt Visual Studio eigene Testseiten zur Verfügung, die im Internet Explorer erscheinen.

Auf der ersten Testseite finden Sie eine Zusammenstellung aller vom Webdienst exportierten Methoden:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1363_0.png)

Klicken Sie auf GetDirectories und rufen Sie die Methode auf, so erscheint eine weitere Testseite:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1364_0.png)

Geben Sie für den Parameter path einen sinnvollen Pfad ein und klicken Sie dann auf die Schaltfläche "Aufrufen". Das gelieferte Ergebnis mag Sie vielleicht enttäuschen, denn Sie sehen lediglich die XML-Darstellung der Daten im Internet Explorer:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1364_1.png)

HINWEIS: Die vom Webdienst gelieferten Daten können von jedem XML-fähigen Client interpretiert und verarbeitet werden (siehe nachfolgendes Rezept!)

## Bemerkungen

- Webdienste sind Klassen, deren Methoden Sie über das Internet aufrufen können, so als wären diese Klassen auf Ihrem Rechner installiert.
- Ein Webdienst hat keine eigene Oberfläche.
- Dank SOAP sind Webdienste in der Lage, nicht nur einfache Datentypen zu übermitteln, sondern auch komplette Objekte und Arrays.
- Im Unterschied zu einer ASP.NET-Anwendung werden keine HTML-Seiten zurückgegeben, sondern in einem XML-Dokument verpackte Daten und Objekte. Damit kann jede XML-fähige Anwendung – unabhängig von Betriebssystem oder Programmiersprache – den Web-Service verwenden.

## R479 Einen Webdienst-Client erstellen

In diesem Rezept wollen wir auf den in
▶ R478 Einen XML-Webdienst programmieren
erstellen Web-Service mit einem Windows-Client zuzugreifen, der neben der Darstellung der Server-Verzeichnis-/Dateistruktur auch einige rudimentäre Bearbeitungsfunktionen bereitstellt (Upload, Download).
Mehr zu den allgemeinen Grundlagen (TreeView, Dateifunktionen) finden Sie im Rezept
▶ R363 Einen Verzeichnisbaum in eine TreeView einlesen
das die gleiche Aufgabenstellung ohne Webservice realisiert.

## Oberfläche

Erstellen Sie zunächst ein neues Windows Forms-Projekt und fügen Sie in Form1 neben einer TreeView eine ListBox sowie drei Buttons ein (siehe Laufzeitansicht). Zusätzlich nutzen Sie noch einen OpenFileDialog und einen SaveFileDialog zur Auswahl von Dateinamen.
Im folgenden Schritt müssen wir zunächst den Zugriff auf den Webservice realisieren. Dazu binden wir einen Webverweis ein (im Projektmappen-Explorer klicken Sie mit der rechten Maustaste auf Verweise und wählen im Kontextmenü den Eintrag Webverweis hinzufügen).
Es erscheint das Dialogfeld Webverweis hinzufügen. Geben Sie ganz oben als Adresse die URL Ihres WebService2 ein: http://localhost:50419/Server/FileCommander.asmx und vergessen Sie das abschließende Bestätigen mit der Eingabetaste nicht.

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1366_0.png)

Wenn Sie im Vorgängerrezept alles richtig gemacht haben (die Instanz des Webservice muss noch laufen), so erscheint nach einer kleinen Weile im linken Fenster des Dialogfeldes die gleiche Testseite, wie Sie sie bereits aus dem Vorgängerrezept kennen.

Klicken Sie auf die Schaltfläche Verweis hinzufügen am rechten Rand.

Im Projektmappen-Explorer sehen Sie den hinzugefügten Webverweis unter localhost:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1366_1.png)

### Quelltext

```csharp
using System.IO;

public partial class Form1 : Form
{
    ...

Eine Instanz unseres Webservice:
    localhost.FileCommander fc;

protected override void OnLoad(EventArgs e)
{
    ...

Instanz erstellen:
    fc = new Client.localhost.FileCommander();
}
```

HINWEIS: Ab hier kann die FileCommander-Klasse wie eine normale lokale Klasse genutzt werden.

Die bereits bekannten Funktionen zum Füllen der TreeView, jetzt allerdings mit dem Aufruf von Webmethoden:

```csharp
TreeNode rootNode = new TreeNode("C:\\"); // Wurzelknoten erzeugen
treeView1.Nodes.Add(rootNode);
addChildNodes(rootNode); // untergeordnete Ebene füllen und
treeView1.Nodes[0].Expand(); // ... expandieren
base.OnLoad(e);
}
```

Fügt die Knoten der untergeordneten Verzeichnisebene hinzu:

```csharp
private void addChildNodes(TreeNode dirNode)
{
    foreach (string s in fc.GetDirectories(dirNode.FullPath))
    {
        TreeNode newNode = new TreeNode(s);
        dirNode.Nodes.Add(newNode);
        newNode.Nodes.Add("*"); // Child-Knoten erhält Platzhalterzeichen
    }
}
```

Ein Knoten wurde expandiert:

```csharp
private void treeView1_BeforeExpand(object sender, TreeViewCancelEventArgs e)
{
    if (e.Node.Nodes[0].Text == "*")
    // falls sich um ein Platzhalterknoten handelt
    {
        treeView1.BeginUpdate(); // erneutes Zeichnen deaktivieren
        e.Node.Nodes.Clear(); // Platzhalterknoten löschen
        addChildNodes(e.Node); // alle untergeordneten Knoten hinzufügen
        treeView1.EndUpdate(); // erneutes Zeichnen aktivieren
    }
}
```

Die Knoten-Auswahl wurde geändert:

```csharp
private void treeView1_AfterSelect(object sender, TreeViewEventArgs e)
{
    listBox1.Items.Clear();
    listBox1.Items.AddRange(fc.GetFiles(e.Node.FullPath));
}
```

Der Upload erfordert etwas mehr Arbeit:

```csharp
private void button2_Click(object sender, EventArgs e)
{
    if (openFileDialog1.ShowDialog() == DialogResult.OK)
    {
        FileInfo fi = new FileInfo(openFileDialog1.FileName);
```

Auswahl der Datei:

```csharp
Byte[] data = File.ReadAllBytes(openFileDialog1.FileName);
```

Byte-Array an den Webservice übertragen:

```csharp
if (fc.UploadFile(treeView1.SelectedNode.FullPath + "\\" + fi.Name, data))
{
```

Hat alles geklappt, aktualisieren wir die ListBox:

```csharp
listBox1.Items.Clear();
    listBox1.Items.AddRange(fc.GetFiles(treeView1.SelectedNode.FullPath));
    }
```

Der Datei-Download:

```csharp
private void button3_Click(object sender, EventArgs e)
{
    if (saveFileDialog1.ShowDialog() == DialogResult.OK)
    {
```

Auch hier arbeiten wir wieder mit einem Byte-Array als "Transport-Medium":

```csharp
Byte[] data = fc.DownloadFile(treeView1.SelectedNode.FullPath + "\\" +
    (string)listBox1.SelectedItem);
```

Im Erfolgsfall werden die Daten gespeichert:

```csharp
if (data != null)
```
