# Quelltext

```
using Word = Microsoft.Office.Interop.Word;

public partial class Form1 : Form
{

```

Es geht los:

```
private void button1_Click(object sender, EventArgs e)
{

```

Grundlage für die Verbindung zu Word ist eine implizit typisierte lokale Variable vom Typ ApplicationClass:

```
var wordapp = new Word.Application();
```

Der Ablauf ist mit wenigen Worten erklärt: Nach der Initialisierung der Variablen können Sie alle Methoden des Application-Objekts verwenden. Bevor Sie lange in der Word-Dokumentation herumstochern, ist es sinnvoller, ein Word-Makro aufzuzeichnen und dieses entsprechend zu modifizieren. Zum einen haben Sie gleich die korrekte Syntax, zum anderen sparen Sie sich jede Menge Arbeit.

Bei Problemen kniefen wir an dieser Stelle:

```
if (wordapp == null)
{
 MessageBox.Show("Konnte keine Verbindung zu Word herstellen!");
 return;
}
```

Word sichtbar machen (standardmäßig wird Word nicht angezeigt):

```
wordapp.Visible = true;
```

Ein neues Dokument erzeugen:

```
wordapp.Documents.Add();
if (wordapp.ActiveWindow.View.SplitSpecial != 0)
 wordapp.ActiveWindow.Panes[2].Close();
if (((int)wordapp.ActiveWindow.ActivePane.View.Type == 1)
 || ((int)wordapp.ActiveWindow.ActivePane.View.Type == 2)
 || ((int)wordapp.ActiveWindow.ActivePane.View.Type == 5))
 wordapp.ActiveWindow.ActivePane.View.Type =
 Word.WdViewType.wdPrintView;
```

Kopfzeile erzeugen:

```
wordapp.ActiveWindow.ActivePane.View.SeekView =
 Word.WdSeekView.wdSeekCurrentPageHeader;
wordapp.Selection.Font.Name = "Times New Roman";
wordapp.Selection.Font.Size = 12;
```