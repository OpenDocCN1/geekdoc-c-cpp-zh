# # Die aktuelle Uhrzeit anzeigen

Die aktuelle Uhrzeit erscheint in einem Label.

```
```csharp
timer1.Enabled = true;
timer1.Interval = 1000;
...
private void timer1_Tick(object sender, System.EventArgs e)
{
    label1.Text = DateTime.Now.ToString("hh:mm:ss");
}
```
```

# # Die Uhrzeit von String- in DateTime-Datentyp umwandeln

Sie haben z.B. eine INI-Datei, in der eine Uhrzeit steht (Format: "21:00") und wollen diesen Wert irgendwie in einen DateTime-Datentyp "quetschen".

```
```csharp
string s = "21:00";
DateTime d = Convert.ToDateTime(s);
label1.Text = d.ToShortTimeString();    // zeigt "21:00"
```
```

# # Kurze Alternative zur if-Anweisung

Beim Auswerten von C#-Code werden Sie vielleicht hin und wieder auf ein Konstrukt wie dieses stoßen:

```
```csharp
label1.Text = checkBox1.Checked ? "Ja" : "Mein";
```
```

Das ist gleichbedeutend mit:

```
```csharp
if (checkBox1.Checked) label1.text = "Ja";
else label1.Text = "Mein";
```
```

Beim folgenden Code erhält die Variable i den Wert 1 oder 2 in Abhängigkeit von einer booleschen Variablen:

```
```csharp
int i = checkBox1.Checked ? 1 : 2;
```
```