```
OleDbConnection conn =
new OleDbConnection("Provider=Microsoft.Jet.OLEDB.4.0; Data Source=Wordwind.mdb");

string cmdStr =
"SELECT ArtikelNr,Artikelname,LieferEinheit,Einzelpreis,Mindestbestand FROM Artikel";

OleDbCommand cmd = new OleDbCommand(cmdStr, conn);
```

Nun geht es um das Füllen des DataSets mit Hilfe der DataAdapters:

```
OleDbDataAdapter da = new OleDbDataAdapter(cmd);
DataSet ds = new DataSet();
conn.Open();
da.Fill(ds, "Artikelliste");
conn.Close();
```

Die Datenbankverbindung ist ab jetzt wieder getrennt, und der Benutzer arbeitet mit dem abgekoppelten DataSet quasi wie mit einer Mindatenbank:

```
DataTable dt = ds.Tables["Artikelliste"];
```

Nachdem je eine Zeilen- und Spaltenvariable definiert sind, sorgen zwei ineinander verschachtelte foreach-Schleifen für den Durchlauf der Rows- und Columns-Auflistungen der DataTable:

```
foreach (DataRow cRow in dt.Rows)
{
    foreach (DataColumn cCol in dt.Columns)
    listBox1.Items.Add(cCol.ColumnName + " = " + cRow[cCol.Ordinal].ToString());
    listBox1.Items.Add("-------------------------------");
}
}
```

> HINWEIS: Vielleicht wundert Euch Sie, dass im obigen Code sowohl das DataTable- als auch das DataRow-Objekt lediglich deklariert, nicht aber mit dem new-Konstruktor instanziiert wurden. Der Grund: Beide Objekte sind bereits im DataSet vorhanden und brauchen deshalb nicht nochmals erzeugt zu werden! Benötigt werden lediglich Zeiger auf die Objektvariablen.

# Test

Nach dem Klick auf den Button erscheint der Inhalt der Artikel-Tabelle in der ListBox.