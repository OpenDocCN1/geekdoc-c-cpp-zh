In der Abbildung erkennen Sie, dass momentan 52 Prozesse auf dem PC laufen und OpenOffice, mit dem der Autor gerade arbeitet, hier 192 Module beansprucht und in 7 verschiedenen Threads läuft.

# R239 Ein externes Programm starten

Möchten Sie Ihrer .NET-Anwendung heraus andere Prozesse, d.h. Programme, starten, bieten sich Ihnen unter C# zahlreiche Möglichkeiten und Optionen an. Das vorliegende Beispiel soll Ihnen einen schnellen Einstieg vermitteln.

# Oberfläche

Entwerfen Sie eine Oberfläche entsprechend folgender Abbildung:

![](bbox=[0.112, 0.412, 0.642, 0.542])

Über die TextBox kann zur Laufzeit Name und Pfad für eine Anwendung eingegeben werden.

# Quelltext

```
public partial class Form1 : Form
{
    private void Button1_Click(object sender, System.EventArgs e)
    {
    }
```

Erzeugen eines Process-Objekts:

```
Process proc = new Process();
```

Parametrieren (welche Anwendung soll gestartet werden) und Aufruf:

```
proc.StartInfo.FileName = textBox1.Text;
proc.Start();
```

> HINWEIS: Diese Methode wartet nicht auf das Prozess-Ende, die Programmausführung wird direkt fortgesetzt.