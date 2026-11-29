
Das Hinzufügen des ListViewItem-Objekts zur ListView-Komponente entspricht dem Hinzufügen einer Zeile:

```
}
listView1.Items.Add(item);
}
}
```

### Test

Die angezeigte Tabelle entspricht exakt dem Inhalt des Arrays.

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_282_0.png)

### Bemerkungen

Der naheliegende Gedanke, es mal weniger kompliziert mit einer ListBox zu versuchen, führt in die Irre, denn diese eignet sich leider nicht für eine tabellenförmige Zahlendarstellung, siehe

- R79 Die ListBox kennen lernen

Die showListView-Routine ist universell einsetzbar, da sie jedes übergebene Array entgegennimmt und nicht von dessen Abmessungen abhängig ist.

## R93 Eine ListView mit dem Inhalt eines DataSets füllen

Um sich den Inhalt eines DataSets zu betrachten, werden Sie natürlich zunächst an eine DataGridView- bzw. eine DataGrid-Komponente denken, die bereits über “eingebaute” Fähigkeiten zur Datenbindung verfügen (siehe ADO.NET-Kapitel 15).

Als einfache Alternativlösung kommt (zumindest wenn es nur um die Anzeige, und nicht auch um das Editieren der Daten geht) auch eine ListView-Komponente infrage, deren Datenbindungsfähigkeit Sie allerdings "per Hand" programmieren müssen.

Das ListView Control bietet nicht nur ideale Möglichkeiten zur Anzeige von Informationen aus dem Dateisystem (siehe Windows-Explorer), sondern auch aus XML-Dateien oder Datenbanken. Typischerweise wird das ListView Control in Verbindung mit verschiedenen Grafiksymbolen eingesetzt, die in der Regel aus einer ImageList stammen. Zusammen mit dem beschreibenden Text repräsentieren diese Icons jeweils ein ListViewItem.

Zusätzlich können aber zu einem ListViewItem beliebig vieler SubItems hinzugefügt werden, die weitere Informationen speichern. Wenn zum Beispiel eine ListView eine Liste von Dateien darstellen soll, so können die SubItems weitere Details, wie die Dateigröße oder das Änderungsdatum, anzeigen. Die folgende Abbildung verdeutlicht dies an Hand des Datei-Explorers von Windows, wenn Sie im Ansicht-Menü den Eintrag Details gewählt haben.

| Name | Änderungsdatum | Größe |
| :--- | :--- | :--- |
| 04 RessourcenAuslesen | 13.02.2008 10:14 | |
| DataSet ListView | 19.02.2008 18:28 | |
| FirstListBox | 20.11.2007 12:20 | |
| ListView Sort | 19.02.2008 22:06 | |
| ListView Sort_2 | 20.02.2008 08:47 | |
| ListViewSort | 19.02.2008 12:35 | |
| SerialPort.VM | 07.01.2008 18:46 | |
| InsKochbuch.odt | 18.02.2008 12:12 | 145 KB |
| NotifyIcon.ocd | 12.01.2008 19:40 | 78 KB |

HINWEIS: Um SubItem-Informationen anzeigen zu können, müssen Sie die View-Eigenschaft der ListView auf View.Details einstellen.

Doch das war noch nicht alles. Sie müssen auch ColumnHeader-Objekte erzeugen und diese zur Columns-Property der ListView hinzufügen. Auf diese Weise kann eine Anzeige ähnlich wie in einem DataGrid- bzw. DataGridView-Control erreicht werden.

Das vorliegende Rezept demonstriert die Programmierung für die Anzeige der Artikel-Tabelle der Datenbank Nordwind.mdb. Auf die Zugabe von Icons wird dabei verzichtet.

### Oberfläche

Auf das Startformular setzen Sie einfach eine entsprechend aufgezoomte ListView-Komponente (siehe Laufzeitabbildung am Schluss des Rezepts).

### Quellcode

```
using System.Data.OleDb;

public partial class Form1 : Form
{

```

Im Konstruktor von Form1 werden die ListView konfiguriert und die Anzeige aufgerufen:

```
public Form1()
{
    InitializeComponent();

    initializeListView(); // ListView initialisieren
    displayList(); // DataSet-Inhalt in ListView anzeigen
}
```

Die Initialisierungsroutine:

```
private void initializeListView()
{

```

Wichtig ist das Einstellen der Detailansicht:

```
listView1.View = View.Details;
```

Weitere Einstellungen:

```
listView1.AllowColumnReorder = true; // Spalten verschiebbar
listView1.GridLines = true; // Gitterlinien anzeigen
```

Die Items in aufsteigender Reihenfolge sortieren:

```
listView1.Sorting = SortOrder.Ascending;
```

Spalten für jedes ListViewItem hinzufügen:

```
listView1.Columns.Add("Artikelname", 200, HorizontalAlignment.Left);
listView1.Columns.Add("Artikelnr.", 70, HorizontalAlignment.Left);
listView1.Columns.Add("Einzelpreis", 70, HorizontalAlignment.Right);
listView1.Columns.Add("Verfallsdatum", 100, HorizontalAlignment.Left);
```

Die folgende Hilfsmethode stellt eine Verbindung zur Datenbank Nordwind.mdb her (die Datenbank befindet sich im Anwendungsverzeichnis) und liefert ein DataSet mit dem Inhalt der Artikel-Tabelle. Da der Code nicht unmittelbar mit dem Inhalt des vorliegenden Rezepts im Zusammenhang steht (dem DataSet ist es egal, woher die Daten kommen), wird auf eine Kommentierung verzichtet:

```
public DataSet getArtikels()
{
    OleDbConnection conn = new OleDbConnection(
        "Provider=Microsoft.Jet.OLEDB.4.0;Data Source=Nordwind.mdb;");
```

```
string selStr =
    "SELECT ArtikelNr, Artikelname, Einzelpreis, Verfallsdatum FROM Artikel";
OleDbDataAdapter da = new OleDbDataAdapter(selStr, conn);
try
{
    DataSet ds = new DataSet();
    conn.Open();
    da.Fill(ds, "Artikel");
    conn.Close();
    return ds;
}
catch (Exception ex)
{
    MessageBox.Show(ex.Message, "Kann nicht auf die Daten zugreifen!",
    MessageBoxButtons.OK, MessageBoxIcon.Error);
    conn.Close();
    return null;
}
}
```

### DataSet-Inhalt in der ListView anzeigen:

```
private void displayList()
{
}
```

### Das DataSet wird gefüllt:

```
DataSet ds = getArtikels();
```

### Die Artikel-Tabelle aus dem DataSet holen:

```
DataTable dt = ds.Tables["Artikel"];
```

### Alle DataRows in der DataTable durchfahren:

```
for (int i = 0; i < dt.Rows.Count; i++)
```

### Das DataRow-Objekt der i-ten Zeile:

```
DataRow dr = dt.Rows[i];
```

### Ein ListViewItem erzeugen:

```
ListViewItem lvi = new ListViewItem(dr["Artikelname"].ToString());
```

### Drei Subitems zum ListViewItem hinzufügen:

```
lvi.SubItems.Add(dr["Artikelname"].ToString());
lvi.SubItems.Add(dr["Einzelpreis"].ToString());
DateTime d = Convert.ToDateTime(dr["Verfallsdatum"]);
lvi.SubItems.Add(d.ToString("d"));
```

Eine komplette Zeile (ein ListViewItem mit drei SubItems) zur ListView hinzufügen:

```
listView1.Items.Add(lvi);
}
```

### Test

Wenige Sekunden nach Programmstart erscheint die gefüllte ListView, sortiert nach den Einträgen in der linken Spalte (das sind die eigentlichen ListViewItems, die anderen Spalten zeigen die SubItems).

HINWEIS: Fassen Sie die Spaltenköpfe mit der Maus an und verändern Sie die Reihenfolge der Spalten.

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_286_0.png)

### Bemerkungen

- Die Spalte Verfallsdatum gehört nicht zur standardmäßigen Artikel-Tabelle der Nordwind-Datenbank und wurde nur hinzugefügt, um neben String, Decimal und Int32 auch noch den Datentyp DateTime untersuchen zu können.

- Wie Sie gesehen haben, wird die Sortierfunktion im ListView Control durch dessen Sorting Eigenschaft bereitgestellt. Damit konnten wir aber lediglich die SortingOrder (Ascending, Descending, None) für die ListViewItems definieren. Das betrifft in unserem Beispiel also nur die Spalte Artikelname. Wollen wir aber nach einer der SubItem-Spalten (ArtikelNr, Einzelpreis, Verfallsdatum) sortieren lassen, so müssen wir eine entsprechende Sortierung selbst definieren (siehe folgendes Rezept).

## R94 In der ListView nach beliebigen Spalten sortieren

Wollen Sie nicht nur nach der ListViewItem-Spalte, sondern auch nach beliebigen SubItem-Spalten der ListView sortieren, müssen Sie der ListViewItemSorter-Eigenschaft der ListView die Instanz einer von der IComparer-Schnittstelle abgeleiteten benutzerdefinierten Klasse zuweisen. In dieser Klasse muss die von der Schnittstelle gegebene Compare-Methode für die verschiedenen, in den SubItems verpackten Datentypen von Ihnen selbst implementiert werden.

Das vorliegende Rezept erweitert das Vorgängerrezept R93 um eine benutzerdefinierte Sortierungsklasse CListViewItemComparer, sodass auch eine Sortierung der ListView nach den Spalten ArtikelNr, Einzelpreis und Verfallsdatum möglich wird.

Für den Einsteiger dürfte dieses Beispiel darüber hinaus eine gute Übung in Sachen Schnittstellenverarbeitung sein.

### Oberfläche

Diese besteht lediglich aus einer ListView, die auf dem Startformular Form1 abgesetzt wird (siehe Vorgängerrezept).

### Quellcode CListViewItemComparer

Fügen Sie zum Vorgängerprojekt eine neue Klasse mit dem Namen CListViewItemComparer hinzu.

Wenn Sie den Rahmencode der Klasse über das Menü Projekt/Klasse hinzufügen... erzeugen lassen, sind bereits die wichtigsten Namensräume standardmäßig eingebunden. Zusätzlich binden Sie ein:

```
using System.Windows.Forms; // wegen SortOrder
using System.Collections; // wegen IComparer

Nun kann es losgehen:

namespace WindowsFormsApplication1
{
   public class CListViewItemComparer : IComparer
   {

```

Die folgenden privaten Variablen werden zweckmäßigerweise gleich bei ihrer Deklaration initialisiert.
