Nachfolgend können Sie die Beschreibung (Text) und die Schriftattribute der drei Label verändern.

![](bbox=[0.12, 0.155, 0.54, 0.485])

Es ist typisch für Web-Anwendungen, dass es keine festen Pixel-Größen für die Schriftgröße mehr gibt, sondern lediglich allgemeine Angaben wie Small, Medium und Large.

Und zum Schluss bitte nicht vergessen:

> HINWEIS: Setzen Sie die AutoPostBack-Eigenschaft der drei TextBoxen auf True!

# Quelltext

Gehen Sie über den Projektmappen-Explorer zur Code-Ansicht Default.aspx.cs (bitte nicht mit der HTML-Ansicht verwechseln). Abgesehen von einigen wenigen Unterschieden ist die Programmierung identisch mit der von Windows Forms-Anwendungen.

Der Rahmencode des Event-Handlers für das Load-Ereignis der Web Form ist bereits vorgefertigt. Unmittelbar zuvor deklarieren wir die benötigten Variablen.

Beim Laden der Seite werden den Variablen Anfangswerte zugewiesen¹ und die Textboxen damit initialisiert:

```
...
using System.Web;
using System.Web.Security;
```

¹ Auf das Initialisieren der globalen Variablen bereits beim Deklarieren müssen wir leider verzichten, da sich dies sonst bei jedem Neuaufruf der Seite wiederholen würde. Es erfolgt also nur die einfache Deklaration.