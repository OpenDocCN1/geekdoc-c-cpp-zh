
```csharp
DataColumn col2 = dt.Columns.Add("Klnr", typeof(System.Int32));
col2.AllowDBNull = false;

DataColumn col3 = dt.Columns.Add("GesamtNetto", typeof(System.Decimal));
col3.DefaultValue = 0;

DataColumn col4 = dt.Columns.Add("Bemerkung", typeof(System.String));
col4.DefaultValue = "";
col4.MaxLength = 50;

return dt;
}
```

Der Aufruf obiger Methode und das Verbinden mit dem DataGridView erfolgen im Konstruktor-code:

```csharp
public Form1()
{
    InitializeComponent();
    dt = getDataTable();
    dataGridView1.DataSource = dt; // Datengitter an DataTable anbinden
    formatDataGridView(dataGridView1); // ... und formatieren
}
```

Es erleichtert das Verständnis, wenn wir nicht mit dem Lesen, sondern mit dem Abspeichern der DataTable beginnen:

```csharp
private void button2_Click(object sender, System.EventArgs e)
{
    FileStream wStream = new FileStream("Belege.dat", FileMode.OpenOrCreate,
    FileAccess.Write);
    BinaryWriter bWriter = new BinaryWriter(wStream);
}
```

Wichtig für das spätere Auslesen der Datei ist, dass wir als ersten Wert die Zeilenzahl der DataTable abspeichern:

```csharp
bWriter.Write(dt.Rows.Count); // am Dateianfang steht die Anzahl der Datensätze
```

Jede Zeile der DataTable wird nun einzeln abgespeichert, die Typkonvertierung ist wegen des Object-Datentyps der DataRow-Elemente erforderlich:

```csharp
foreach (DataRow rw in dt.Rows)
{
    bWriter.Write((int)(rw["Klnr"]));
    bWriter.Write((rw["Eingangsdatum"]).ToString());
    bWriter.Write((int)(rw["Kunnr"]));
    bWriter.Write((decimal)(rw["GesamtNetto"]));
    bWriter.Write((rw["Bemerkung"]).ToString());
}
```

```csharp
bWriter.Flush(); // Puffer => Datei
bWriter.Close();
wStream.Close();
}
```

Von der Datei laden:

```csharp
private void button1_Click(object sender, System.EventArgs e)
{
    FileStream rStream = new FileStream("Belege.dat", FileMode.OpenOrCreate,
    FileAccess.Read);
    BinaryReader bReader = new BinaryReader(rStream);
}
```

Zuerst muss die Anzahl der in der Datei abgespeicherten Datensätze eingelesen werden:

```csharp
int max = bReader.ReadInt32();
if (rStream.Length > 0)
    // kein Lesen bei leerer bzw. neu angelegter Datei
{
```

Nun den Dateiinhalt zeilenweise einlesen und in die DataRow schreiben:

```csharp
for (int i=1; i<=max; i++)
{
```

Eine neue DataRow mit exakt derselben Struktur wie die DataTable erzeugen:

```csharp
DataRow rw = dt.NewRow();
```

Die Spalten der Zeile mit Werten füllen:

```csharp
rw["Nr"] = bReader.ReadInt32();
rw["EingangsDatum"] = Convert.ToDateTime(bReader.ReadString());
rw["Kulanz"] = bReader.ReadInt32();
rw["GesamtNetto"] = bReader.ReadDecimal();
rw["Bemerkung"] = bReader.ReadString();
```

Schließlich die komplett beschriebene DataRow zur DataTable hinzufügen:

```csharp
dt.Rows.Add(rw);
}
bReader.Close();
rStream.Close();
}
```

Die Anzeige löschen wir, indem wir die komplette DataTable löschen:

```csharp
private void button3_Click(object sender, System.EventArgs e)
{
    dt.Clear();
}
```

Das Formatieren des DataGridView beschränken wir auf die Spalten EingangsDatum und GesamtNetto:

```csharp
private void formatDataGridView(DataGridView dgv)
{
    // Datum:
    dgv.Columns.Remove("EingangsDatum");
    DataGridViewTextBoxColumn tbc1 = new DataGridViewTextBoxColumn();
```

```csharp
tbc1.DataPropertyName = "EingangsDatum";
tbc1.HeaderText = "EingangsDatum";
tbc1.Width = 90;
tbc1.DefaultCellStyle.Format = "d";
tbc1.DefaultCellStyle.Alignment = DataGridViewContentAlignment.MiddleCenter;
tbc1.DisplayIndex = 1;
dgv.Columns.Add(tbc1);
// Währung:
dgv.Columns.Remove("GesamtNetto");
DataGridViewTextBoxColumn tbc2 = new DataGridViewTextBoxColumn();
tbc2.DataPropertyName = "GesamtNetto";
tbc2.HeaderText = "GesamtNetto";
tbc2.Width = 80;
tbc2.DefaultCellStyle.Format = "c";
tbc2.DefaultCellStyle.Alignment = DataGridViewContentAlignment.MiddleRight;
tbc2.DefaultCellStyle.Font = new Font(dataGridView1.Font, FontStyle.Bold);
tbc2.DisplayIndex = 3;
dgv.Columns.Add(tbc2);
}
```

### Test

Tragen Sie gleich zu Beginn einige Datensätze ein. Der Wert in der Nr-Spalte wird (dank AutoIncrement=true) automatisch ergänzt. Sie können Datensätze editieren oder mit der Entf-Taste löschen. Durch die Esc-Taste oder Strg+Z lassen sich Änderungen rückgängig machen.

Speichern Sie ab, löschen Sie die Anzeige und laden Sie dann erneut!

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1227_0.png)

HINWEIS: Die erzeugte Datei Belege.dat finden Sie im \bin\Debug-Unterverzeichnis des erstellten Projekts.

## Bemerkungen

Wie man nicht nur eine einfache DataTable, sondern ein komplettes DataSet mit zwei über eine Relation verknüpften Tabellen "per Hand" erzeugt, ist Teil des Rezepts

- ▶ R373 Ein DataSet in einen XML-String konvertieren

Wie

- ▶ R416 Eine DataTable in einer XML-Datei abspeichern

zeigt, kann man eine DataTable auch mit deutlich weniger Code auf der Festplatte ablegen.

## R416 Eine DataTable in einer XML-Datei abspeichern

Genauso wie ein DataSet verfügt auch eine DataTable über die Methoden ReadXml und WriteXml, mit denen es direkt von einer XML-Datei gelesen bzw. in diese geschrieben werden kann. Im vorhergehenden Rezept

- ▶ R415 DataTable erzeugen und in Binärdatei speichern

musste relativ aufwändig mit FileStream, BinaryReader, BinaryWriter etc. gearbeitet werden, um die Datenpersistenz zu gewährleisten. Wenn Sie aber die DataTable statt in einer Binärdatei in einer XML-Datei abspeichern, können Sie sich einige Codezeilen ersparen.

### Oberfläche

Diese entspricht 100%-ig dem Vorgängerrezept.

### Quellcode

Der Code hinter den Schaltflächen "von Datei laden" und "in Datei abspeichern" vereinfacht sich drastisch (der übrige Code bleibt unverändert):

```csharp
private void button1_Click(object sender, EventArgs e) // von Datei laden
{
    dt.ReadXml("Belege.xml");
}

private void button2_Click(object sender, EventArgs e) // in Datei abspeichern
{
    dt.WriteXml("Belege.xml", XmlWriteMode.WriteSchema); // Inhalt plus Schemainformationen
}
```

### Test

Im Vergleich zum Vorgängerrezept R415 ist kein unterschiedliches Verhalten festzustellen, allerdings befindet sich jetzt im Anwendungsverzeichnis keine Binär- sondern eine XML-Datei (Belege.xml).

```xml
<?xml version="1.0" standalone="yes" ?>
<NewDataSet Id="NewDataSet" xmlns="http://www.w3.org/2001/XMLSchema"
  xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
  <xs:schema Id="NewDataSet" xmlns="" xmlns:xs="http://www.w3.org/2001/XMLSchema" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
    <xs:element name="NewDataSet" msdata:IsDataSet="true" msdata:MainDataTable="Belege">
      <xs:complexType>
        <xs:choice minOccurs="0" maxOccurs="unbounded">
          <xs:element name="Belege">
            <xs:complexType>
              <xs:sequence>
                <xs:element name="Nr" msdata:AutoIncrement="true" xs:sqlint minOccurs="0" />
                <xs:element name="Datum" msdata:DateTimeMode="UnspecifiedLocal" default="2006-04-28T11:47:33.08825+02:00" />
                <xs:element name="Kultur" type="xs:string" />
                <xs:element name="Betrag" type="xs:decimal" default="0" minOccurs="0" />
                <xs:element name="Bemerkung" default="" minOccurs="0">
                  <xs:simpleType>
                    <xs:restriction base="xs:string">
                      <xs:maxLength value="50" />
                    </xs:restriction>
                  </xs:simpleType>
                </xs:element>
              </xs:sequence>
            </xs:complexType>
          </xs:element>
        </xs:choice>
      </xs:complexType>
    </xs:element>
  </xs:schema>
</NewDataSet>
<Belege>
  <EingangsDatum>2006-05-01T10:00:00+02:00</EingangsDatum>
  <Kultur>3</Kultur>
  <Betrag>12.5</Betrag>
  <Bemerkung>Geschenkt!</Bemerkung>
</Belege>
<Belege>
  <EingangsDatum>2006-05-03T00:00:00+02:00</EingangsDatum>
</Belege>
```

## R417 Die RemotingFormat-Property des DataSets nutzen

Neben der RemotingFormat-Eigenschaft des DataSets kommen in diesem Rezept auch weitere ADO.NET-Features zum Einsatz, wie die (seit der Version 2.0) verbesserten Anwendungseinstellungen und der ConnectionStringBuilder.

> HINWEIS: Voraussetzung ist eine SQL-Server-Installation und das Vorhandensein der Northwind-Datenbank auf dem SQL-Server!
