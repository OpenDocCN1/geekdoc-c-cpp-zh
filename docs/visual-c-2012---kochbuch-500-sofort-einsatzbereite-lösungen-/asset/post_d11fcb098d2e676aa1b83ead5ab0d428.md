
```
tbc.DisplayIndex = 2;
dataGridView1.Columns.Add(tbc);
}
```

### Test

Nach Eingabe sinnvoller Datumswerte dürfte sich Ihnen der folgende Anblick bieten:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1194_0.png)

### Bemerkungen

- Vergessen Sie nicht, den Namen der Auswahlabfrage [UmSätze nach Jahr] in eckige Klammern einzuschließen!
- Ein entsprechendes Rezept für den Microsoft SQL Server finden Sie unter
  - R401 Gespeicherte Prozeduren aufrufen

## R403 Parametrierte Abfragen unter MS Access ausführen

Parametrierte Abfragen sind normale SQL-Anweisungen, die Sie selbst definieren und mit Parametern ausstatten. Wir wollen dies anhand der Tabelle Bestellungen unserer Nordwind.mdb-Datenbank demonstrieren, indem wir uns die in einem bestimmten Zeitabschnitt registrierten Bestellungen anzeigen lassen.

### Oberfläche

Für unser Testformular verwenden wir ein DataGridView, zwei TextBoxen und einen Button.

### Quellcode

```
using System.Data.OleDb;

public partial class Form1 : Form
{
    ...
    private void button1_Click(object sender, System.EventArgs e)
    {
        string comStr = "Provider=Microsoft.Jet.OLEDB.4.0; Data Source=Nordwind.mdb;";
        OleDbConnection com = new OleDbConnection(comStr);
        OleDbDataAdapter da = new OleDbDataAdapter("SELECT * FROM Bestellungen " +
            "WHERE Bestelldatum BETWEEN ? AND ?", com);
        da.SelectCommand.Parameters.Add("@?", OleDbType.DBDate).Value =
            Convert.ToDateTime(textBox1.Text);
        da.SelectCommand.Parameters.Add("@?", OleDbType.DBDate).Value =
            Convert.ToDateTime(textBox2.Text);
        DataSet ds = new DataSet();
        try
        {
            com.Open();
            da.Fill(ds, "AbfrageBestellungen");
            com.Close();
        }
        catch (Exception ex)
        {
            MessageBox.Show(ex.ToString());
        }
        dataGridView1.DataSource = ds;
        dataGridView1.DataMember = "AbfrageBestellungen";
    }
}
```

### Test

Nach Eingabe einigermaßen sinnvoller Datumswerte dürfte sich Ihnen ein Anblick entsprechend folgender Abbildung bieten:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1195_0.png)

## R404 Parametrierte Abfragen für SQL Server ausführen

Dieses Rezept ist das Pendant zu

- R403 Parametrierte Abfragen unter MS Access ausführen,

wobei jetzt auf die Northwind-Datenbank des SQL Servers zugegriffen wird.

### Oberfläche

Auch für dieses Testformular brauchen wir nur ein DataGridView, zwei TextBoxen und einen Button.

### Quellcode

```
using System.Data.SqlClient;

public partial class Form1 : Form
{
    ...
    private void button1_Click(object sender, System.EventArgs e)
    {
    }
}
```

Für unser Beispiel wurde die Northwind-Datenbank nicht auf dem SQL Server installiert, sondern sie befindet sich in einer separaten Datei Northwind.mdf, die wir vorher in das Anwendungsverzeichnis kopiert haben.

```
string connStr = "Data Source=(LocalDB)\\v11.0;AttachDbFilename=|DataDirectory|\\Northwind.mdf;Integrated Security=True;User Instance=False";
```

Falls sich die Datenbank bereits auf dem SQL Server befindet, können Sie beispielsweise die folgende Verbindungszeichenfolge verwenden:

```
// string connStr =
//     "Data Source=.\SQLEXPRESS; Initial Catalog=Northwind; Integrated Security=True";
```

Die Verbindung herstellen:

```
SqlConnection conn = new SqlConnection(connStr);
SqlDataAdapter da = new SqlDataAdapter("SELECT * FROM Orders WHERE " +
    "OrderDate BETWEEN @Beginning_Date AND @Ending_Date", conn);
da.SelectCommand.Parameters.Add("@Beginning_Date", SqlDbType.DateTime).Value =
    Convert.ToDateTime(textBox1.Text);
da.SelectCommand.Parameters.Add("@Ending_Date", SqlDbType.DateTime).Value =
    Convert.ToDateTime(textBox2.Text);
DataSet ds = new DataSet();
try
{
    conn.Open();
    da.Fill(ds, "AbfrageBestellungen");
    conn.Close();
}
catch (Exception ex)
{
    MessageBox.Show(ex.ToString());
    dataGridView1.DataSource = ds;
    dataGridView1.DataMember = "AbfrageBestellungen";
}
```

### Test

Das Ergebnis ist vergleichbar mit dem von

- R403 Parametrierte Abfragen unter MS Access ausführen

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1197_0.png)

## R405 Datumswerte in SQL-Anweisungen einbauen

Anstatt Parameter zu verwenden, kann man Datumswerte auch direkt in die SQL-Anweisung einbauen, was weniger Aufwand erfordert. Allerdings ist dabei auf die richtige Ländereinstellung (en-US) und die richtige Formatierung des Datums zu achten, welches bei Access in Rauten (#) und beim SQL Server in Hochkommata (') einzuschließen ist.

### Oberfläche

Diesmal greifen wir mit einer gemeinsamen Oberfläche sowohl auf die Access-Datenbank Nordwind als auch auf die SQL Server-Datenbank Northwind zu. Gebraucht werden neben dem Startformular ein DataGridView für die Ergebnisanzeige, zwei TextBoxen für die Eingabe von Anfangs- und Enddatum, ein Label zur Kontrollanzeige des SQL-Strings und zwei Buttons für die Verbindungsaufnahme mit der jeweiligen Datenbank.

### Quellcode

```
using System.Data.OleDb;
using System.Data.SqlClient;
using System.Globalization;

public partial class Form1 : Form
{
    ...
}
```

Die folgende Funktion überführt einen übergebenen DateTime-Wert in einen der angloamerikanischen Kultur entsprechenden Datumsstring mit einer für das Datenbanksystem Access geeigneten Formatierung:

```
public string getSQLdate(DateTime d)
{
    return "#" + d.ToString("d", new CultureInfo("en-US")) + "#";
}
```

Verbindungsaufnahme mit Nordwind und Anzeige aller Bestellungen, die im vorgegebenen Datumsrahmen liegen:

```
private void button1_Click(object sender, EventArgs e)
{
    DateTime d1 = Convert.ToDateTime(textBox1.Text);
    DateTime d2 = Convert.ToDateTime(textBox2.Text);
    string sqlStr = "SELECT * FROM Bestellungen WHERE Bestelldatum BETWEEN " +
        getSQLdate(d1) + " AND " + getSQLdate(d2);

    label1.Text = sqlStr;
    string connStr = "Provider=Microsoft.Jet.OLEDB.4.0; Data Source=Nordwind.mdb;";
    OleDbConnection conn = new OleDbConnection(connStr);
    OleDbDataAdapter da = new OleDbDataAdapter(sqlStr, conn);
    DataTable dt = new DataTable();
    conn.Open();
    da.Fill(dt);
    conn.Close();
    dataGridView1.DataSource = dt;
}
```

Völlig analog erfolgt der Zugriff auf die Northwind-Datenbank des SQL Servers, wobei besonders auf die geringfügig abweichende Datumsformatierung zu achten ist:

```
public string getSQLdate2(DateTime d)
{
    return "'" + d.ToString("MM.dd.yyyy") + "'";
}
```

```
private void button2_Click(object sender, EventArgs e)
{
    DateTime d1 = Convert.ToDateTime(textBox1.Text);
    DateTime d2 = Convert.ToDateTime(textBox2.Text);
    string sqlStr = "SELECT * FROM Orders WHERE OrderDate BETWEEN " +
        getSQLdate2(d1) + " AND " + getSQLdate2(d2);

    label1.Text = sqlStr;
    string connStr = "Data Source=(LocalDB)\\v11.0;AttachDbFilename=|DataDirectory|\\Northwind.mdf;Integrated Security=True;User Instance=False";
    SqlConnection conn = new SqlConnection(connStr);
    SqlDataAdapter da = new SqlDataAdapter(sqlStr, conn);
    DataTable dt = new DataTable();
    conn.Open();
    da.Fill(dt);
    conn.Close();
    dataGridView1.DataSource = dt;
}
```

### Test

Falls sich Northwind.mdb im Projektverzeichnis befindet und Northwind im SQL Server installiert wurde, dürfte es keine Probleme beim wechselseitigen Anzeigen der Inhalte geben.

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1199_0.png)

## R406 Die Datenbank manuell aktualisieren

Aktualisieren (UPDATE), Hinzufügen (INSERT) und Löschen (DELETE) von Datensätzen zählen zu den kritischen Datenbankoperationen, die weitaus mehr Aufmerksamkeit erfordern, als eine einfache SELECT-Abfrage.

In diesem Rezept wollen wir die manuelle Programmierung dieser Operationen demonstrieren. "Manuell" bedeutet hier, dass wir uns selbst um das Erstellen der parametrisierten Update-, Insert-, InsertCommand- und DeleteCommand-Objekte kümmern müssen und dies nicht einem CommandBuilder überlassen wollen.

Ganz im Einklang mit der ADO.NET-Philosophie müssen wir in drei Etappen vorgehen:

- Das DataSet mit der Datenbank verbinden, um bestimmte Datensätze von dort abzuholen (hierzu wird das SelectCommand-Objekt des DataAdapters eingesetzt).
- Bei abgekoppelter Datenbank die Änderungen direkt im DataSet vornehmen (hierzu ist eine SQL-Anweisung leider untauglich, da das DataSet kein SQL kennt).
- Das DataSet irgendwann mal wieder mit der Datenbank verbinden, um deren Inhalte zu aktualisieren (hierzu werden UpdateCommand-, InsertCommand- und DeleteCommand-Objekt des DataAdapters gebraucht).

Grundlage unseres Beispielprogramms ist die Artikel-Tabelle aus Nordwind.mdb.

### Oberfläche

Neben zwei Buttons zum Anzeigen und Aktualisieren brauchen wir noch eine DataGridView-Komponente (siehe Laufzeitabbildung).

### Quellcode

```
using System.Data.OleDb;

public partial class Form1 : Form
{

    Die wichtigsten Objekte sollten global verfügbar sein:
    private OleDbConnection conn = new OleDbConnection(
        "Provider=Microsoft.Jet.OLEDB.4.0;Data Source=Nordwind.mdb;");
    private OleDbDataAdapter da = null;
    private DataSet ds = null;
    ...

    Die Methode getArtikel liefert ein gefülltes DataSet zurück:
    public DataSet getArtikel()
    {
    }

    SelectCommand-Objekt für DataAdapter erstellen (geschieht automatisch beim Instanzieren):
    string selStr =
        "SELECT ArtikelNr, Artikelname, Einzelpreis, Mindestbestand FROM Artikel" +
        "ORDER BY Artikelname";
    da = new OleDbDataAdapter(selStr, conn);
}
```
