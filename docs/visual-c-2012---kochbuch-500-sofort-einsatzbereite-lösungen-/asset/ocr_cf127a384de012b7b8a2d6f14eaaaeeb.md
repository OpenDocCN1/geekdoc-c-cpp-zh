```
base.WndProc(ref m);
break;
...
}
}
```

# # Test

Starten Sie die Anwendung und kopieren Sie aus einer anderen Anwendung etwas in die Zwischenablage oder drücken Sie einfach Alt+Druck.

Das Programm in Aktion:

![](bbox=[0.11, 0.35, 0.72, 0.55])

# # R234 Das Datei-Eigenschaftenfenster anzeigen

Sicher kennen Sie auch den Datei-Eigenschaftendialog aus der Windows-Umgebung. Bevor Sie mühsam versuchen, diesen "nachzubauen", rufen Sie diesen doch direkt aus ihrem Programm per API auf.

# # Oberfläche

Fügen Sie in ein Windows Form lediglich eine OpenFileDialog-Komponente zur Dateiauswahl und einen Button ein.

# # Quelltext

```
using System.Runtime.InteropServices;
...
public partial class Form1 : Form
{
```