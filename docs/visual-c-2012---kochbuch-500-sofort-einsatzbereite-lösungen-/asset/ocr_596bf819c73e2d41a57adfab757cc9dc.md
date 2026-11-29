# Test

Ohne viele Worte:

![](bbox=[0.12, 0.185, 0.765, 0.395])

# R289 Ein Balkendiagramm zeichnen

Zwar gibt es mittlerweile .NET-Komponenten, die diese Aufgabe erledigen, doch in diesem Rezept geht es vor allem um das Vermitteln von Grundlagenwissen in der Grafikprogrammierung, wie z.B.

+   - der Einsatz der TranslateTransform-Methode des Graphics-Objekts,
+   - der Unterschied zwischen DrawLine und DrawLines,
+   - die maßstabsgerechte Unterteilung und Beschriftung von Achsen
+   - oder ganz allgemein die Darstellung eines Funktionsdiagramms, dessen Werte in einem Array abgelegt sind.

# Oberfläche

Dazu gibt es nicht viel zu sagen (siehe Laufzeitabbildung), wichtig ist nur, dass auf dem Formular genügend Platz für das Diagramm freigehalten wird.

# Quelltext

```
public partial class Form1 : Form
{

Eine ganze Reihe von globalen Konstanten und Variablen bestimmen das spätere Outfit des Diagramms:

Die Werte für die Verschiebung des Koordinatensystems (Pixel):

private const float x0 = 50, y0 = 100;
```