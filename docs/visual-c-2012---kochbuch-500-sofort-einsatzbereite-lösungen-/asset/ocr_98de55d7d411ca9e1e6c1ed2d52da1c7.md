![](bbox=[0.11, 0.11, 0.36, 0.37])

Um eine sinnvolle praktische Anwendung des SerialPort-Controls mit geringstem Aufwand zu demonstrieren, verwenden wir hier als Peripheriegerät ein Digitalvoltmeter (z.B. DT9602R) mit serieller Schnittstelle". Es dürfte aber auch jedes andere DVM mit serieller Schnittstelle geeignet sein. Die folgende Abbildung zeigt das DVM beim Messen einer Batteriespannung, oben sieht man das Kabel, welches zum seriellen COM-Port des PC führt.

# Oberfläche

Auf das Startformular Form1 setzen Sie ein mittels BorderStyle-, Font- und Color- Eigenschaften statisch herausgeputztes Label, welches als Anzeigeelement dienen soll. Weiterhin benötigen Sie als Herzstück natürlich das SerialPort-Control sowie einen simplen Button zum Beenden.

Beim SerialPort-Control können Sie es meist bei den im Eigenschaftenfenster vorgegebenen Standardeigenschaften belassen (DataBits = 8; Parity = None; StopBits = One; ..). lassen. Lediglich die Eigenschaften PortName und BaudRate müssen Sie individuell anpassen. Letzteren Wert können Sie in der Regel dem Datenblatt des DVM entnehmen (z.B. Baudrate 2400 für das verwendete DT9602R). Und noch etwas sollten Sie nicht vergessen:

> HINWEIS: In unserem Fall ist die DtrEnable-Eigenschaft des SerialPort-Controls auf True zu setzen!

# Quellcode

```
using System;
using System.Windows.Forms;
using System.IO.Ports;

public partial class Form1 : form
```