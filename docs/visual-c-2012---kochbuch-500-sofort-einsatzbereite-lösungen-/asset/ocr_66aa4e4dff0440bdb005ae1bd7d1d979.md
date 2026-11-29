```
listBox1_Items.Add(s);
}
```

# Test

![](bbox=[0.11, 0.23, 0.52, 0.4])

# R367 Das Einlesen einer Datei mit ProgressBar anzeigen

Dieses Rezept demonstriert das Erzeugen und Laden einer größeren Textdatei, wobei der Ladefortschritt in einer ProgressBar angezeigt wird.

# Oberfläche

Auf das Startformular setzen Sie eine TextBox (Multiline = True), eine ProgressBar und einen Button (siehe Laufzeitansicht).

# Quellcode

```
...
using System.IO;
...
public partial class Form1 : Form
{
    ...

Zunächst legen wir den Verzeichnisnamen, den Dateinamen und die Länge der Datei fest:
private string dirName = @"C:\Temp";
private string fileName = "Test.txt";
private const int len = 50000;

Beim Laden des Formulars werden Verzeichnis und Datei erzeugt. Über einen Zufallsgenerator wird die Datei mit zufälligen Zeichen (ASCII-Code zwischen 32 und 127) gefüllt.
protected override void OnLoad(EventArgs e)
{

```