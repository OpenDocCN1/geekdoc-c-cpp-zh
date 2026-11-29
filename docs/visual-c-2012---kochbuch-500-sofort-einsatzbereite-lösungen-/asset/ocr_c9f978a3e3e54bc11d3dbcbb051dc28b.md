```
showListView(A, ListView1); // Anzeige in linker ListView
```

Gleiches geschieht mit Matrix B:

```
CMatrix B = new CMatrix(rows - 1, cols - 1);
for (int i = 0; i < B.Rows; i++)
    for (int j = 0; j < B.Cols; j++)
        B[i, j] = rnd.Next(100);
showListView(B, ListView2); // Anzeige in mittlerer ListView
```

Die resultierende Matrix C berechnen wir – in Abhängigkeit vom geklickten Button – mit der ersten oder mit der zweiten Überladung der Add-Methode:

# HINWEIS: Beide Überladungen der Add-Methode leisten absolut das Gleiche, nur die Aufruf-Syntax ist unterschiedlich!

```
CMatrix C;
if ((Button) sender == button1)
    C = Matrix.Add(A, B); // Aufruf über statische Methode
else
{
    C = A.Add(B); // Aufruf über Instanzen-Methode
    showListView(C, ListView3); // Resultatanzeige in rechter ListView
}
```

Der Anzeigeroutine showListView werden ein CMatrix-Objekt und eine ListView-Komponente übergeben:

```
private void showListView(CMatrix M, ListView lv)
{
    lv.Clear();
```

Alle Spalten erzeugen und beschriften:

```
tv.Columns.Add("", 20, HorizontalAlignment.Right); // linke (leere) Randspalte
for (int j = 0; j < M.Cols; j++) // alle Spalten erzeugen
```

Spaltennummerierung und Formatierung in Kopfzeile:

```
lv.Columns.Add(j.ToString(), 30, HorizontalAlignment.Right);
```

Alle Zeilen erzeugen, beschriften und Zeilen füllen:

```
for (int i = 0; i < M.Rows; i++)
{
```

Pro Zeile ein ListViewItem, Zeilennummerierung in linke Randspalte eintragen:

```
ListViewItem item = new ListViewItem(i.ToString());
for (int j = 0; j < M.Cols; j++)
```

Alle Zellen füllen (pro Zelle ein Subitem):

```
item.Subitems.Add(M[i, j].ToString());
```