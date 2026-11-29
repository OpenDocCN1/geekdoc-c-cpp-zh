```
using System;
using System.Windows.Forms;
...
namespace Maximum3
{
 public partial class Form1 : Form
 {
 ...
 private void button1_Click(object sender, EventArgs e)
 {
 // Hier müssen Ihre C#-Anweisungen eingefügt werden!
 }
 }
}
```

Füllen Sie den Körper des Eventhandlers mit den erforderlichen Anweisungen aus, sodass der komplette Eventhandler schließlich folgendermaßen aussieht:

```
private void button1_Click(object sender, EventArgs e)
{
 try
 {
 int a = Convert.ToInt32(textBox1.Text); // Eingabe a
 int max = a; // Initialisieren von max
 int b = Convert.ToInt32(textBox2.Text); // Eingabe b
 if (b > max) max = b; // Bedingung
 int c = Convert.ToInt32(textBox3.Text); // Eingabe c
 if (c > max) max = c; // Bedingung
 label1.Text = "Das Maximum ist " + max.ToString() + "!"; // Ergebnisausgabe
 }
 catch(Exception ex)
 {
 MessageBox.Show(ex.Message, "Fehler"); // Fehlermeldung
 }
}
```

**HINWEIS:** Beim Vergleich mit der Konsolenanwendung erkennen Sie, dass Ein- und Ausgabe deutlich einfacher und übersichtlicher geworden sind!

# Test

Nachdem Sie das Projekt abgespeichert haben, kompilieren und starten Sie das Programm mit der F5-Taste (oder durch Klick auf die entsprechende kleine Schaltfläche mit dem grünen Dreieck auf der Symbolleiste von Visual Studio).

Wenn Sie die Programmbedienung mit der bei einer Konsolenanwendung vergleichen, so stoßen Sie auf ein Hauptmerkmal der Windows-Programmierung: Eine fest vorgeschriebene Reihenfolge für die Benutzereingaben gibt es nicht mehr!