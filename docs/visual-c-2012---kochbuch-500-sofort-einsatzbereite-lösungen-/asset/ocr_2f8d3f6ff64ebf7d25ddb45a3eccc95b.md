Die Eigenschaft SortOrder liest oder schreibt die Sortierrichtung:

```
public SortOrder Order
{
    set { orderOfSort = value; }
    get { return orderOfSort; }
}
}
```

# Quellcode Form1

Am Quelltext von Form1 sind folgende Ergänzungen vorzunehmen:

```
...
public partial class Form1 : Form
{
...
```

Den Sortierer für die ListView erzeugen:

```
private ClistViewItemComparer lviComparer = new ClistViewItemComparer();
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
}
```