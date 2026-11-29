Hier laufen z.B. drei Instanzen von Form1:

![](bbox=[0.11, 0.155, 0.68, 0.285])

# Bemerkungen

+   Normalerweise werden alle über die Taskbar erreichbaren Anwendungen durch Doppelklick geöffnet. Damit wir zusätzlich zum Kontextmenü, auch noch dieses Feature haben, weisen wir auf der Ereignis-Seite des Eigenschaftenfensters von notifyIcon1 dem DoubleClick-Event das Ereignis berlinToolStripMenuItem_Click zu. Damit reagiert unser Symbol auch auf Doppelklick und zeigt dann standardmäßig das Fenster mit der aktuellen Systemzeit an.

+   Bei den meisten über die Taskleiste zu startenden Anwendungen soll – im Unterschied zu unserem Programm – ein Mehrfachstart verhindert werden, d.h., es ist nur eine Instanz zulässig. Diese Förderung lässt sich mit einem so genannten Mutex erfüllen, das ist ein spezielles Systemobjekt zur Synchronisierung des Zugriffs von mehreren Threads auf eine Ressource (siehe unser Buch [Visual C# 2012 – Grundlagen und Profiwissen]).

# R92 Ein Array in einer ListView anzeigen

Häufig benötigt man für die tabellenförmige Ausgabe von Zahlen eine scrollbare Komponente. Das vorliegende Rezept zeigt, wie man den Inhalt eines zweidimensionalen Integer-Arrays in einer ListView darstellen kann. Zugegebenermaßen ist die ListView nicht gerade ein Musterbeispiel an Bedienfreundlichkeit. Anstatt einen einfachen indizierten Zugriff zu ermöglichen, müssen wir mit Item- und SubItem-Objekten kämpfen.

# Oberfläche

Ein Formular mit einer ListView, der wir die Eigenschaften View = Details und GridLines = True zuweisen, und ein Button genügen (siehe Laufzeitansicht).

# Quellcode

```
public partial class Form1 : form
{
...
```