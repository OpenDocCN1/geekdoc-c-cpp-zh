# Quelltext

```
using System.Diagnostics;
...
public partial class Form1 : Form
{
    private void button1_Click(object sender, EventArgs e)
    {

```

Ein neues ProcessStartInfo-Objekt erzeugen, dabei geben Sie bereits den gewünschten Startpfad an:

```
ProcessStartInfo psi = new ProcessStartInfo("c:\\");
```

Zusätzlich müssen Sie noch das Verb festlegen, in diesem Fall "find":

```
psi.Verb = "find";
```

Der Rest ist Routine, wir starten einen neuen Prozess, in diesem Fall die Shell:

```
Process.Start(psi);
```

```
}
}
```

# Test

Nach Klick auf den Button öffnet sich der Such-Assistent:

![](bbox=[0.112, 0.54, 0.875, 0.795])

Ein direktes Feedback, welche Dateien gesucht bzw. gefunden wurden, haben Sie in diesem Fall natürlich nicht. Da müssen Sie schon eine eigene Lösung realisieren, siehe dazu

+   ▶ R358 Dateien rekursiv suchen