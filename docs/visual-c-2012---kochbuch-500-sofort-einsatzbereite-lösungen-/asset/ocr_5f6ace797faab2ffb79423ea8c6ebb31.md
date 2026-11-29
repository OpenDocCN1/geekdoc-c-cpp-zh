# Quellcode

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

    initialzeListView(); // ListView initialisieren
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
ListView1.View = View.Details;
```

Weitere Einstellungen:

```
ListView1.AllowColumnReorder = true; // Spalten verschiebbar
ListView1.GridLines = true; // Gitterlinien anzeigen
```

Die Items in aufsteigender Reihenfolge sortieren:

```
ListView1.Sorting = SortOrder.Ascending;
```

Spalten für jedes ListViewItem hinzufügen:

```
ListView1.Columns.Add("Artikelname", 200, HorizontalAlignment.Left);
ListView1.Columns.Add("Artikelnr.", 70, HorizontalAlignment.Left);
ListView1.Columns.Add("Einzelpreis", 70, HorizontalAlignment.Right);
ListView1.Columns.Add("Verfallsdatum", 100, HorizontalAlignment.Left);
```

Die folgende Hilfsmethode stellt eine Verbindung zur Datenbank Nordwind.mdb her (die Datenbank befindet sich im Anwendungsverzeichnis) und liefert ein DataSet mit dem Inhalt der Artikel-Tabelle. Da der Code nicht unmittelbar mit dem Inhalt des vorliegenden Rezepts im Zusammenhang steht (dem DataSet ist es egal, woher die Daten kommen), wird auf eine Kommentierung verzichtet:

```
public DataSet getArtikels()
{
    OleDbConnection conn = new OleDbConnection(
        "Provider=Microsoft.Jet.OLEDB.4.0;Data Source=Nordwind.mdb;");
```