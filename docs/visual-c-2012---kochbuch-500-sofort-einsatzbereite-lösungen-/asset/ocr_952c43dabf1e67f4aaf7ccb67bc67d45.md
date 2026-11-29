# Test

Nach dem Start können Sie eine entsprechend große Bitmap laden und verschieben:

![](bbox=[0.11, 0.19, 0.7, 0.49])

# R295 Eine Bitmap erzeugen und als Datei speichern

Die Lösung dieses ziemlich häufig auftretenden Problems soll an einem kleinen Beispiel demonstriert werden.

# Oberfläche

Benötigt werden lediglich ein Windows Form und ein Button.

# Quelltext

```
Importieren Sie zunächst den folgenden Namespace, um sich etwas Schreibarbeit zu ersparen:
using System.Drawing.Imaging;

public partial class Form1 : Form
{

Der Klick auf den Button:

private void Button1_Click(object sender, EventArgs e)
{

```