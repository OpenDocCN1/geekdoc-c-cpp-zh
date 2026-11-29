# Oberfläche

Wir brauchen ein mit einer ListView-Komponente bestücktes Startformular Form1, ein attraktiv herausgeputztes Label und einen Button (siehe Laufzeitabbildung).

# Quellcode

```
```csharp
using System.Data.OleDb;
public partial class Form1 : Form
{
    ...
}
```
```

Die Verbindungszeichenfolge zur Datenbank, die sich auch hier direkt im Anwendungsverzeichnis befindet:

```
```csharp
private const string CONNSTR = "Provider=Microsoft.Jet.OLEDB.4.0; Data Source=Nordwind.mdb";
```
```

Nach einem Klick auf die Schaltfläche soll die Verbindung hergestellt werden:

```
```csharp
private void button1_Click(object sender, EventArgs e)
{
    const string SQLSTR = "SELECT Kundene, Firma, Funktion FROM Kunden";
    OleDbConnection conn = new OleDbConnection(CONNSTR);
}
```
```

Nun kann ein Command-Objekt erzeugt werden:

```
```csharp
OleDbCommand cmd = new OleDbCommand(SQLSTR, conn);
```
```

Last but not least wird der Verweis auf einen DataReader benötigt (das Instanzieren erfolgt erst später, nach Öffnen der Verbindung!):

```
```csharp
OleDbDataReader dr = null;
```
```

Die folgenden Anweisungen dienen lediglich zur Vorbereitung der ListView-Anzeige und sind für das Verständnis des DataReaders von untergeordneter Bedeutung:

```
```csharp
ListViewItem lvwItem;
listView1.View = View.Details;
listView1.AllowColumnReorder = true;
listView1.FullRowSelect = true;
listView1.Items.Clear();
listView1.Columns.Add("Kundene", 100, HorizontalAlignment.Left);
listView1.Columns.Add("Firma", 80, HorizontalAlignment.Left);
listView1.Columns.Add("Funktion", 80, HorizontalAlignment.Left);
```
```

Nach dem Öffnen der Verbindung wird das DataReader-Objekt durch Übergabe an die ExecuteReader-Methode des Command-Objekts instanziert und der "Schnelldurchlauf" durch die Datensätze und deren Anzeige im ListView kann beginnen:

```
```csharp
try
{
    cmd.Connection.Open();
```
```