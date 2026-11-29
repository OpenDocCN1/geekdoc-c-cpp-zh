Eine On...-Methode konvertiert und prüft die hereinkommenden Daten und löst das Ereignis aus:

```
public void OnNumberChanged(string s)
{
```

Es folgt die “Geschäftslogik” unserer Anwendung. Die Typkonvertierung mittels TryParse ist einfacher als die mit try ... catch und erlaubt auch das Zuweisen eines Standardwerts:

```
if ((int32.TryParse(s, out _wert))
{ wert = 0; }
else if (_wert > 50)
{ wert = 50; }
```

Wenn mindestens eine Ereignisbehandlung angeschlossen ist, wird das Ereignis ausgelöst, wobei die geänderten Daten mitgegeben werden:

```
if (this.NumberChanged != null)
{ this.NumberChanged(_wert.ToString());
}
```

# Form1 und Form2

Der Quellcode für beide Observer ist identisch und wird deshalb hier nur für Form1 abgedruckt:

```
public partial class Form1 : Form
{
...
```

Die im Ereignis übergebenen Daten vom Subjekt anzeigen (typisch für einen Observer):

```
public void updateDisplay(string info)
{
 textBox1.Text = info;
}
```

Eine “Nebenaufgabe” des Observers (eigentlich soll er ja nur “beobachten”) ist hier das direkte Zuweisen der Eingabedaten an das Subjekt (die Datenklasse):

```
private void textBox1_KeyUp(object sender, KeyEventArgs e)
{
 MainForm.Daten.OnNumberChanged(textBox1.Text);
}
```

# MainForm

Dieses Formular dient hier allein der übersichtlichen “Verwaltung” des MS-Event-Pattern:

```
public partial class Mainform : Form
{
```