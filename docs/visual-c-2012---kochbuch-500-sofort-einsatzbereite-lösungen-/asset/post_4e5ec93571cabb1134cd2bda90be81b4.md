
Die Spalte, nach der sortiert werden soll:

```
private int colToSort = 0;
```

Die Sortierfolge (aufsteigend, absteigend, ohne):

```
private SortOrder orderOfSort = SortOrder.None;
```

Damit der Vergleich unabhängig von der Groß-/Kleinschreibung vonstatten geht:

```
private CaseInsensitiveComparer objectCompare = new CaseInsensitiveComparer();
```

Die folgende Compare-Methode ist vom IComparer Interface geerbt und muss deshalb zwangsläufig implementiert werden, sie nimmt zwei Parameter vom Object-Datentyp entgegen, die zu vergleichenden Elemente enthalten. Beim Aufruf der Sort-Methode der ListView wird das der ListViewItemSorter-Property zugewiesene ClsListViewItemComparer-Objekt benutzt, um dessen Compare-Methode aufzurufen.

Der Rückgabewert ist 0 bei Gleichheit, negativ wenn x kleiner als y und positiv wenn x größer als y ist.

```
public int Compare(object x, object y)
{
    int compResult = 0;
    ListViewItem lviX, lviY;
}
```

Die zu vergleichenden Objekte werden zunächst in ListViewItem Objekte konvertiert:

```
lviX = (ListViewItem) x;
lviY = (ListViewItem) y;
```

Die Bestimmung des Typs der zu vergleichenden Objekte erfolgt nach der Versuch und Irrtum-Methode. Nacheinander wird versucht, die Objekte in die Datentypen DateTime, Decimal und letztlich String zu konvertieren (siehe Methodenimplementierungen weiter unten)

```
try
{
    compResult = CompareDateTime(lviX, lviY);
}
catch
{
    try
    {
        compResult = CompareDecimal(lviX, lviY);
    }
    catch
    {
        compResult = CompareString(lviX, lviY);
    }
}
```

Den Rückgabewert in Abhängigkeit von der Sortierrichtung ermitteln:

```
if (orderOfSort == SortOrder.Ascending)
{
    return compResult;
}
else if (orderOfSort == SortOrder.Descending)
{
    return (-compResult);
}
else
{
    return 0; // bei Gleichheit
}
}
```

Die drei internen datentypspezifischen Vergleichsfunktionen:

Beide Datumswerte vergleichen:

```
private int CompareDateTime(ListViewItem lviX, ListViewItem lviY)
{
    DateTime firstDate = DateTime.Parse(lviX.SubItems[colToSort].Text);
    DateTime secondDate = DateTime.Parse(lviY.SubItems[colToSort].Text);

    int compareResult = DateTime.Compare(firstDate, secondDate);
    return compareResult;
}
```

Beide Dezimalwerte vergleichen:

```
private int CompareDecimal(ListViewItem lviX, ListViewItem lviY)
{
    Decimal firstValue = Decimal.Parse(lviX.SubItems[colToSort].Text);
    Decimal secondValue = Decimal.Parse(lviY.SubItems[colToSort].Text);

    int compareResult = Decimal.Compare(firstValue, secondValue);
    return compareResult;
}
```

Bei Strings einen case-insensitiven Vergleich ausführen:

```
private int CompareString(ListViewItem lviX, ListViewItem lviY)
{
    int compareResult =
        objectCompare.Compare(lviX.SubItems[colToSort].Text, lviY.SubItems[colToSort].Text);
    return compareResult;
}
```

Die Eigenschaft SortColumn liest oder schreibt die Nummer der zu sortierenden Spalte:

```
public int SortColumn
{
    set { colToSort = value; }
    get { return colToSort; }
}
```

Die Eigenschaft SortOrder liest oder schreibt die Sortierrichtung:

```
public SortOrder Order
{
    set { orderOfSort = value; }
    get { return orderOfSort; }
}
}
```

## Quellcode Form1

Am Quelltext von Form1 sind folgende Ergänzungen vorzunehmen:

```
...
public partial class Form1 : Form
{
...
```

Den Sortierer für die ListView erzeugen:

```
private ClsListViewItemComparer lviComparer = new ClsListViewItemComparer();
...
```

Den Sortierer der ListView zuweisen:

```
private void initializeListView()
{
    ...
    listView1.ListViewItemSorter = lviComparer;
}
```

Ein Klick auf den Spaltenkopf startet die Sortierung. Erzeugen Sie deshalb folgenden ColumnClick-Eventhandler für die ListView:

```
private void listView1_ColumnClick(object sender, ColumnClickEventArgs e)
{
```

Ist die geklickte Spalte bereits sortiert, dann soll die Sortierrichtung umgedreht werden:

```
if (e.Column == lviComparer.SortColumn)
{
    if (lviComparer.Order == SortOrder.Ascending)
        lviComparer.Order = SortOrder.Descending;
    else
        lviComparer.Order = SortOrder.Ascending;
}
```

Ist die Spalte unsortiert, so wird die standardmäßige Sortierrichtung (aufsteigend) eingestellt:

```
else
{
    lviComparer.SortColumn = e.Column;
    lviComparer.Order = SortOrder.Ascending;
}
```

Und jetzt endlich passiert es, die ListView wird neu sortiert:

```
listView1.Sort();
}
```

## Test

Nach Programmstart erleben Sie eine Funktionalität, die der Details-Ansicht im Windows-Explorer nahe kommt: Nach Klick auf einen Spaltenkopf werden alle Datensätze dieser Spalte sortiert, ein nochmaliger Klick kehrt die Sortierfolge um.

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_291_0.png)

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_291_1.png)

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_291_2.png)

HINWEIS: Wenn Sie die Eigenschaft LabelEdit der ListView auf True setzen, können Sie im ListView editieren. Ändern Sie dann die Groß-/Kleinschreibung bei den Artikelnamen so werden Sie feststellen, dass dies keinerlei Einfluss auf die Sortierfolge hat.

## Bemerkungen zur Performanceverbesserung

Beim Testen des Programms ist Ihnen sicher aufgefallen, dass zwar die Spalte Verfallsdatum ziemlich schnell sortiert wird, die übrigen Spalten aber eine längere Zeitspanne (einige Sekunden bei nur 100 Datensätzen) brauchen. Die Ursache liegt in der verschiedenen try-catch-Strategie bei der Implementierung der Compare-Methode, nach welcher weitere Abfrageebenen zu durchlaufen sind, um die Datentypen Decimal und String zu ermitteln. Wesentlich schneller geht es, wenn die zu sortierende Spalte direkt im Code der Methode Compare zugewiesen wird:

```
public int Compare(object x, object y)
{
    ...
    switch (colToSort)
    {
        case 0: compResult = CompareString(lviX, lviY); break;
        case 1: compResult = CompareInteger(lviX, lviY); break;
        case 2: compResult = CompareDecimal(lviX, lviY); break;
        case 3: compResult = CompareDateTime(lviX, lviY); break;
    }
    ...
}
```

Der Preis für die höhere Geschwindigkeit ist allerdings der Verzicht auf die Allgemeingültigkeit der Klasse ClsListViewItemComparer, da diese für jedes Projekt neu angepasst werden muss.

## R95 Das Microsoft Chart-Control verwenden

Seit Visual C# 2010 hat auch ein Chart-Control Einzug in den Werkzeugkasten für Windows Forms-Anwendungen gehalten. Sie sind also nicht mehr auf Fremdkomponenten angewiesen.

> HINWEIS: Dieses Control ist mit geringfügigen Änderungen auch unter ASP.NET nutzbar.

An einem einfachen Beispiel wollen wir Ihnen demonstrieren, wie Sie zur Laufzeit Einträge hinzufügen und ändern können. Natürlich bohren wir das Brett wieder einmal an der dünnsten Stelle und verzichten auf große Quellcode-Orgien, wir nutzen einfach die Möglichkeit, ein DataSet als Datenspeicher zu verwenden, an das wir ein DataGridView zur Eingabe und ein Chart-Control zur Ausgabe anbinden.

## Dataset entwerfen

Nachdem Sie eine neue Windows Forms-Anwendung erstellt haben, fügen Sie dem Projekt zunächst ein neues DataSet hinzu (Projekt|Neues Element hinzufügen). Erstellen Sie eine Tabelle "Umsatzentwicklung", mit folgendem Aufbau und speichern Sie das DataSet an.

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_293_0.png)

## Oberfläche

Fügen Sie Form1 zunächst einen SplitContainer hinzu, dessen Orientation-Eigenschaft Sie auf Horizontal setzen. Um das Control im Formular auszurichten, legen Sie Dock auf Fill fest.

In den oberen Teil des SplitContainers fügen Sie ein DataGridView, in den unteren Teil ein Chart-Control ein.

Über das Aufgaben-Menü des DataGridView weisen Sie unser DataSet als Datenquelle zu, es werden automatisch ein DataSet und eine BindingSource in das Fenster eingefügt. Legen Sie für die BindingSource die DataMember-Eigenschaft auf "Umsatzentwicklung" fest. Damit ist das DataGridView mit dem DataSet verbunden.

Nachfolgend können wir uns dem Chart-Control zuwenden. Legen Sie zunächst DataSource auf die bereits vorhandene BindingSource-Komponente fest. Nun lassen sich auch die einzelnen Datenreihen an die Tabellenspalten binden. Öffnen Sie dazu den Series-Editor und legen Sie sowohl den XValueMember als auch den YValueMember entsprechend Ihren Wünschen fest.

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_293_1.png)
