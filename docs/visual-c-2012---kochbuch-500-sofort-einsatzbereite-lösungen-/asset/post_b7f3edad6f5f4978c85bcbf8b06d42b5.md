
## Oberfläche

Für das Startformular benötigen Sie ein DataGridView, eine ComboBox und eine TextBox (siehe Laufzeitansicht).

## Quellcode

```
using System.Data.OleDb;
public partial class Form1 : Form
{
    ...
    private DataView dv = null;
    private void Form1_Load(object sender, EventArgs e)
    {
        OleDbConnection conn = new OleDbConnection(
            "Provider=Microsoft.Jet.OLEDB.4.0; Data Source=Nordwind.mdb;");
        OleDbCommand cmd = new OleDbCommand("SELECT * FROM Kunden", conn);
        OleDbDataAdapter da = new OleDbDataAdapter(cmd);
        DataTable dt = new DataTable("Kundenliste");
        conn.Open();
        da.Fill(dt);
        conn.Close();
        dv = new DataView(dt); // oder dv = dt.DefaultView;
    }
```

Die Übertragung der Spaltenbezeichner in die ComboBox:

```
foreach (DataColumn c in dt.Columns)
    comboBox1.Items.Add(c.ColumnName);
```

## Standardanzeige einstellen:

```
comboBox1.SelectedIndex = 2; // Spalte "Kontaktperson"
textBox1.Text = "Ja"; // irgendein Default-Suchbegriff
dataGridView1.DataSource = dv;
```

Die Suche startet nach Betätigen der Enter-Taste:

```
private void textBox1_KeyUp(object sender, KeyEventArgs e)
{
    if (e.KeyCode == Keys.Enter)
    {
        dv.Sort = comboBox1.Text;
        dv.RowFilter = dv.Sort + " LIKE '" + textBox1.Text + "%'";
    }
}
```

## Test

Stellen Sie in der *ComboBox* zuerst die Spalte ein, in der Sie suchen möchten. Geben Sie dann in die *TextBox* ein oder mehrere Zeichen für die Anfangsbuchstaben des Suchbegriffs ein und beenden Sie die Eingabe mit der *Enter*-Taste.

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1238_0.png)

> HINWEIS: Wenn Sie einen leeren Suchbegriff eingeben, wird wieder die komplette Tabelle angezeigt.

## R421 Zwischen DataTable und DataReader umwandeln

ADO.NET bietet auch die Möglichkeit, auf direktem Weg den Inhalt einer *DataTable* bzw. eines *DataSets* in einen *DataReader* zu laden und umgekehrt. Unser Testprogramm demonstriert dies am Beispiel der “Customers”-Tabelle der *Northwind*-Datenbank des SQL Servers.

### Oberfläche

Auf dem Startformular *Form1* platzieren wir eine *ListBox*, ein *DataGridView* und zwei *Buttons* (siehe Laufzeitabbildung).

### Quellcode

Zunächst definieren wir die Verbindungszeichenfolge zum SQL-Server und die SQL-Abfrage:

```
const string CONNSTR =
    "Data Source=(localDB)\\v11.0;AttachDbFilename=|DataDirectory|" +
    "\\Northwind.mdf;Integrated Security=True;User Instance=False";
const string SQL = "SELECT * FROM Customers ORDER BY CompanyName";
```

Eine Hilfsmethode, die den Inhalt eines übergebenen DataReader-Objekts in der ListBox anzeigt:

```
private void showReader(IDataReader dr)
{
    string str;
    string spc = " ";
    listBox1.Items.Clear();
    while (dr.Read())
    {
        str = dr["CustomerID"] + spc;
        str += dr["CompanyName"] + spc;
        str += dr["ContactName"] + spc;
        str += dr["ContactTitle"] + spc;
        str += dr["Address"] + spc;
        str += dr["City"] + spc;
        listBox1.Items.Add(str);
    }
    dr.Close();
}
```

Die Umwandlung DataTable => DataReader:

```
private void button1_Click(object sender, EventArgs e)
{
    SqlConnection conn = new SqlConnection(CONNSTR);
    try
    {
        conn.Open();
        SqlCommand cmd = new SqlCommand(SQL, conn);
        SqlDataAdapter da = new SqlDataAdapter(cmd);
        DataTable dt = new DataTable();
        da.Fill(dt);
    }
}
```

Die Klasse DataTableReader implementiert die IDataReader-Schnittstelle:

```
DataTableReader dtr = new DataTableReader(dt);
ShowReader(dtr);
```

Wir leiten uns diesmal eine ausführliche Fehlerbehandlung:

```
catch (SqlException ex)
{
    MessageBox.Show(ex.Message);
}
catch (InvalidOperationException ex)
{
    MessageBox.Show(ex.Message);
}
catch (Exception ex)
{
    MessageBox.Show(ex.Message);
}
finally
{
    conn.Close();
}
}
```

Die Umwandlung DataReader => DataTable:

```
private void button2_Click(object sender, EventArgs e)
{
    SqlConnection conn = new SqlConnection(CONNSTR);
    try
    {
        conn.Open();
        SqlCommand cmd = new SqlCommand(SQL, conn);
        SqlDataReader dr = cmd.ExecuteReader(CommandBehavior.CloseConnection);
        DataTable dt = new DataTable();
    }
```

Die Load-Methode ermöglicht die Übernahme eines DataReaders:

```
dt.Load(dr, LoadOption.OverwriteChanges);
dataGridView1.DataSource = dt;
}
```

Die nachfolgende Fehlerbehandlung entspricht der obigen und wird deshalb nicht nochmals abgedruckt.

...

}

### Test

Überzeugen Sie sich davon, dass die Umwandlungen in beiden Richtungen funktionieren (siehe folgende Abbildung).

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1241_0.png)

## R422 Steuerelemente manuell an ein DataSet binden

Wer ressourcensparend programmieren will, verzichtet bewusst auf ein typisiertes DataSet und bindet stattdessen die Controls zur Laufzeit manuell an ein normales DataSet bzw. eine DataTable. Im vorliegenden Rezept geht es um die Datenbindung einfacher Steuerelemente (Label, TextBox). Dabei erfahren Sie auch, wie man formatierte Ausgaben (Datum, Währung) erzwingen kann.

Datenbasis ist die Person-Tabelle der Nordwind-Datenbank (MS Access), zu welcher wir noch zusätzlich die Spalte Monatsgehalt hinzugefügt haben, um mehrere Datentypen für die formatierte Datenbindung demonstrieren zu können.

### Benutzerschnittstelle

Gestalten Sie ein Eingabeformular entsprechend der folgenden Abbildung.

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1241_1.png)

Ganz bewusst wird auf einen BindingNavigator verzichtet. Stattdessen haben wir die Navigatorleiste durch einzelne Buttons nachgebildet.

### Quellcode

```
using System.Data.OleDb;

public partial class Form1 : Form
{
    ...
}
```

Auf Formularebene deklarieren wir die global erforderlichen Variablen bzw. Objektreferenzen:

```
private OleDbDataAdapter da = null;
private DataTable dt = null;
```

Die BindingSource verbindet die Anzeige-Controls mit der DataTable:

```
private BindingSource bs = new BindingSource();
```

Beim Laden des Formulars werden die erforderlichen Objekte instanziert und eine DataTable mit den Personal-Datensätzen aus Nordwind.mdb gefüllt. Anschließend richten wir die erforderlichen Datenbindungen der Steuerelemente ein:

```
private void Form1_Load(object sender, EventArgs e)
{
    string connStr = "Provider=Microsoft.Jet.OLEDB.4.0; Data Source=Nordwind.mdb;";
    OleDbConnection conn = new OleDbConnection(connStr);
    string selStr = "SELECT * FROM Personal";
    da = new OleDbDataAdapter(selStr, conn);
}
```

Wir wollen es uns einfach machen und verwenden einen OleDbCommandBuilder, der auf Basis des SELECT-Strings automatisch die für den DataAdapter benötigten Command-Objekte erzeugt:

```
OleDbCommandBuilder cb = new OleDbCommandBuilder(da);
```

Ausführen der SQL-Abfrage (Anlegen und Füllen der Tabelle Personal):

```
dt = new DataTable("Personal");
conn.Open();
da.Fill(dt);
conn.Close();
```

Zuweisen der BindingSource:

```
bs.DataSource = dt;
```

Das Anbinden der Eingabemaske an die DataTable ist bei unformatierter Bindung pro Control mit einer Zeile Code erledigt.

```
label1.DataBindings.Add("Text", bs, "PersonalNr");
textBox1.DataBindings.Add("Text", bs, "Vorname");
textBox2.DataBindings.Add("Text", bs, "Name");
```

```
textBox4.DataBindings.Add("Text", bs, "Funktion");
```

Mit den beiden TextBoxen für Geburtsdatum und Monatsgehalt könnten wir zwar ebenso verfahren, hätten dann aber wenig Freude mit der Anzeige (lästige Sekunden, kein Euro-Symbol ...). Da aber hier eine bestimmte Datums- bzw. Währungsformatierung erwünscht ist, sind separate Binding-Objekte unumgänglich. Deren Format-Event feuert immer dann, wenn das Steuerelement neue Daten anzeigen muss, das Parse-Event dann, wenn der Steuerelement die Daten in die Datenquelle zurückschreiben muss. Beginnen wir mit dem Anbinden der TextBox zur Anzeige des Geburtsdatums:

```
Binding b1 = new Binding("Text", bs, "Geburtsdatum");
```

Aufruf der Formatierungsroutinen (s.u.):

```
b1.Format += new ConvertEventHandler(this.DateToDateString);
b1.Parse += new ConvertEventHandler(this.DateStringToDate);
textBox3.DataBindings.Add(b1);
```

Analog die Währungsformatierung beim Monatsgehalt:

```
Binding b2 = new Binding("Text", bs, "Monatsgehalt");
b2.Format += new ConvertEventHandler(this.DecToCurrString);
b2.Parse += new ConvertEventHandler(this.CurrStringToDec);
textBox5.DataBindings.Add(b2);
}
```

Offen ist noch die Implementierung der vier Eventhandler, die das "Wie" der Formatierungen bestimmen. Beginnen wir mit dem Geburtsdatum:

```
private void DateToDateString(object sender, ConvertEventArgs e) // DataTable => Anzeige
{
    try
    {
        e.Value = Convert.ToDateTime(e.Value).ToString("d.M.yyyy");
    }
    catch()
}
```

```
private void DateStringToDate(object sender, ConvertEventArgs e) // Anzeige => DataTable
{
    e.Value = Convert.ToDateTime(e.Value);
}
```

Die Formatierung des Gehalts als Währung:

```
private void DecToCurrString(object sender, ConvertEventArgs e) // DataTable => Anzeige
{
    try
    {
        e.Value = ((decimal) e.Value).ToString("c");
    }
    catch ()
}
```
