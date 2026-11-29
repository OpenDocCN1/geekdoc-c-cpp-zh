
Die folgende Anweisung sorgt dafür, dass neu hinzugefügte Datensätze sofort einen Primärschlüssel erhalten:

```csharp
da.MissingSchemaAction = MissingSchemaAction.AddWithKey;
conn.Open();
DataSet ds = new DataSet();
da.Fill(ds, "Artikel");
conn.Close();
return ds;
```

Der Methode setArtikel wird ein gefülltes DataSet per Referenz übergeben. Auf Basis von parametrisierten SQL-Befehlen werden für den DataAdapter die UpdateCommand-, InsertCommand- und DeleteCommand-Objekte erstellt, die für das Zurückschreiben der im DataSet vorgenommenen Änderungen in die Datenbank verantwortlich zeichnen.

```csharp
public void setArtikel(ref DataSet ds)
{
}
```

### UpdateCommand-Objekt:

```csharp
string updStr = "UPDATE Artikel SET Artikelname = @p1, Einzelpreis = @p2, " +
"Mindestbestand = @p3 WHERE ArtikelNr = @p4";
OleDbCommand updCmd = new OleDbCommand(updStr, conn);
```

Jede Parameterdefinition mittels Add-Methode benötigt Parametername, Datentyp, Spaltenbreite, Spaltenname (Reihenfolge beachten):

```csharp
updCmd.Parameters.Add("@p1", OleDbType.VarChar, 48, "Artikelname");
updCmd.Parameters.Add("@p2", OleDbType.Currency, 8, "Einzelpreis");
updCmd.Parameters.Add("@p3", OleDbType.SmallInt, 4, "Mindestbestand");
OleDbParameter p4 = updCmd.Parameters.Add("@p4", OleDbType.BigInt);
```

Für die Schlüsselspalte ist der ursprüngliche Schlüsselwert maßgebend:

```csharp
p4.SourceColumn = "ArtikelNr";
p4.SourceVersion = DataRowVersion.Original;
da.UpdateCommand = updCmd;
```

### InsertCommand-Objekt

Dem INSERT-Befehl werden drei Parameter übergeben:

```csharp
string insSql =
"INSERT INTO Artikel (Artikelname, Einzelpreis, Mindestbestand) VALUES (@p1, @p2, @p3)";
OleDbCommand insCmd = new OleDbCommand(insSql, conn);
insCmd.Parameters.Add("@p1", OleDbType.VarChar, 48, "Artikelname");
insCmd.Parameters.Add("@p2", OleDbType.Currency, 8, "Einzelpreis");
insCmd.Parameters.Add("@p3", OleDbType.SmallInt, 4, "Mindestbestand");
da.InsertCommand = insCmd;
```

### DeleteCommand-Objekt:

Die zugrunde liegende DELETE-Anweisung benötigt nur einen einzigen Parameter (den Primärschlüssel). Beim Erzeugen des Parameters ist auch noch die SourceVersion-Eigenschaft zuzuweisen. Der Wert Original bedeutet, dass der Datensatz mit seinem Original-Schlüsselwert (also der ArtikelNr, der er bei seinem Eintreffen in der DataTable hatte) in der Datenbank gesucht und gelöscht wird:

```csharp
string delStr = "DELETE FROM Artikel WHERE ArtikelNr = @p5";
OleDbCommand delCmd = new OleDbCommand(delStr, conn);
OleDbParameter ps = delCmd.Parameters.Add("@p5", OleDbType.BigInt, 4, "ArtikelNr");
```

Datensatz muss unverändert in der Datenquelle vorhanden sein:

```csharp
ps.SourceVersion = DataRowVersion.Original;
da.DeleteCommand = delCmd;
conn.Open();
da.Update(ds, "Artikel");
conn.Close();
}
```

### Anzeigen:

```csharp
private void button1_Click(object sender, EventArgs e)
{
    dataGridView1.DataSource = null;
    ds = getArtikel();
    dataGridView1.DataSource = ds; // DataGridView mit DataSet verbinden
    dataGridView1.DataMember = "Artikel";
    formatDataGridView(dataGridView1);
}
```

### Aktualisieren:

```csharp
private void button2_Click(object sender, EventArgs e)
{
```

Nur die Änderungen zurück in die Datenbank schreiben:

```csharp
DataSet dsl = ds.GetChanges();
if (dsl != null) {
    try
    {
        setArtikel(ref dsl);
    }
```

Die per Referenz zurück gegebenen Datensätze werden mit dem Original-DataSet zusammengeführt:

```csharp
ds.Merge(dsl);
ds.AcceptChanges();
MessageBox.Show("Datenbank wurde aktualisiert!", "Erfolg");
}
catch (Exception ex)
{
    ds.RejectChanges();
```

```csharp
MessageBox.Show(ex.Message, "Fehler");
        }
    }
}
```

### Test

Klicken Sie auf die Anzeigen-Schaltfläche, um das DataSet anzuzeigen. Nehmen Sie dann einige Änderungen direkt im DataGridView vor, fügen Sie Datensätze hinzu (dazu an das Ende des DataGridView scrollen), oder löschen Sie Datensätze (mit Entf-Taste, vorher komplette Zeile markieren). Klicken Sie auf Aktualisieren, um die Änderungen in die Datenbank zu übertragen.

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1203_0.png)

HINWEIS: Lassen Sie sich erneut die Artikel anzeigen, um sich davon zu überzeugen, dass alle Änderungen tatsächlich in der Datenbank gelandet sind.

### Bemerkungen

- Der Code zur Formatierung der Einzelpreis-Spalte des DataGridView wurde hier nicht abgedruckt.
- Es ist auch möglich, mehrere Datensätze hintereinander zu ändern, hinzuzufügen bzw. zu löschen, bevor der Abgleich mit der Datenbank erfolgt.
- In der Regel werden Sie nur die von Ihnen selbst hinzugefügten Datensätze löschen können, da die Original-Datensätze in Relationen zu anderen Tabellen eingebunden sind.
- Für jede zu einem DataSet neu hinzugefügte Zeile gilt die Eigenschaft RowState = Added. Beim Aufruf der Update-Methode des DataAdapter werden all diese Zeilen gesucht und entsprechend dem InsertCommand-Objekt gekapselten INSERT-Befehl zur Datenbank hinzugefügt. Analoges gilt für die Eigenschaften RowState = Modified und UPDATE bzw. RowState = Deleted und DELETE.

## R407 Die Datenbank mit CommandBuilder aktualisieren

Durch den Einsatz eines CommandBuilder-Objekts lässt sich viel Programmierarbeit einsparen, es entfällt der Quellcode zum Erstellen der Update-Command-, Insert-Command- und Delete-Command-Objekte für den DataAdapter.

Der CommandBuilder generiert im Hintergrund aus dem vorhandenen SelectCommand-Objekt automatisch die restlichen Objekte. Wir brauchen uns also – im Unterschied zu R406 – um den aufwändigen Zusammenbau der UPDATE-, INSERT- und DELETE-SQL-Anweisungen und die lästigen Parameterdefinitionen nicht mehr zu kümmern.

### Oberfläche

Die Oberfläche besteht – ebenso wie die von R406 – aus einem DataGridView und zwei Buttons.

### Quellcode

Auch der Code entspricht dem Vorgängerrezept, mit Ausnahme der setArtikel-Methode, die eine dramatische Kürzung erfährt:

```csharp
public void setArtikel(ref DataSet ds)
{
    OleDbCommandBuilder cb = new OleDbCommandBuilder(da);
    conn.Open();
    da.Update(ds, "Artikel");
    conn.Close();
}
```

### Test

Der Test führt erwartungsgemäß zu gleichen Ergebnissen wie beim Vorgängerrezept.

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1204_0.png)

### Bemerkungen

- Zwar kann man sich durch Einsatz eines CommandBuilder-Objekts viel Programmierarbeit ersparen, andererseits steht der Anwender bei der Fehlersuche hilflos da, weil er das grundlegende Handwerkszeug nicht beherrscht.
- Für SELECT-Abfragen über mehrere Tabellen kann der CommandBuilder keine Command-Objekte erstellen.

## R408 Mit Stapel-Abfragen arbeiten

Bekanntlich werden mit einer Stapel- bzw. Batch-Abfrage mehrere SQL-Befehle hintereinander ausgeführt, sodass Sie sich mehrere Datensatzgruppen quasi "in einem Schwung" von der Datenbank abholen können. In diesem Rezept wollen wir uns auf diese Weise Datensätze der beiden Tabellen Customers und Orders der Northwind-Datenbank des SQL Servers anzeigen lassen.

### Oberfläche

Ein DataGridView und zwei Buttons genügen für einen Test (siehe Laufzeitabbildung).

### Quellcode

```csharp
using System.Data.OleDb;
public partial class Form1 : Form
{
    private DataSet ds;
}
```

Alle entscheidenden Dinge geschehen bereits beim Laden des Formulars:

```csharp
private void Form1_Load(object sender, System.EventArgs e)
{
```

Zur Abwechslung werden wir diesmal den OleDb-Provider anstelle des SqlClient-Providers für den Zugriff auf den SQL Server verwenden:

```csharp
OleDbConnection conn = new OleDbConnection();
conn.ConnectionString =
    "Data Source=(local)\\V11.0;AttachDbFilename=|DataDirectory|" +
    "\\Northwind.mdf;Integrated Security=True;User Instance=False;";
```

Die Batch-Abfrage kapselt zwei SELECT-Anweisungen in einem einzigen String:

```csharp
string sqlBatch = "SELECT CustomerID, CompanyName, ContactName, ContactTitle " +
    "FROM Customers WHERE CustomerID = 'ALFKI'; " +
    "SELECT OrderID, OrderDate, RequiredDate, ShippedDate, Freight " +
    "FROM Orders WHERE CustomerID = 'ALFKI';";
```
