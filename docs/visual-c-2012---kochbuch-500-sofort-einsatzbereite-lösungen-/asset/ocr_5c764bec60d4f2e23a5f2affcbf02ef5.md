+   - die Assembly-Klasse (zum Laden der gewünschten Assembly),

+   - die Activator-Klasse (zum Erzeugen der eigentlichen Instanz) und last but not least

+   - die Invoke-Methode (zum Aufrufen der gewünschten Methode).

Ein kleines Beispielprogramm zeigt die Vorgehensweise:

Eine Windows Forms-Anwendung soll zum Berechnen der Summe bzw. der Differenz eine von zwei Assemblies (Addieren.dll, Subtrahieren.dll) dynamisch laden, eine Instanz der jeweils enthaltenen Klasse erzeugen und das Ergebnis mittels Methodenaufruf berechnen.

# # Klassenbibliotheken erstellen

Zunächst erstellen wir die beiden o.g. Assemblies (wählen Sie den Projekttyp Klassenbibliothek). Fügen Sie jeweils eine Klasse hinzu:

```
using System;
using System.Collections.Generic;
using System.Text;

namespace Addieren
{
    public class Compute
    {
        public int Calc(int a, int b)
        {
            return a + b;
        }
    }
}
```

> > HINWEIS: Die Klasse Subtrahieren ist ähnlich einfach aufgebaut, Sie finden die Daten in den Buchbeispielen.

Kompilieren Sie die beiden Assemblies und kopieren Sie später die DLLs in das Projektverzeichnis der eigentlichen Anwendung.

# # Oberfläche

Für unser aufrufendes Windows Forms-Programm genügt die folgende einfache Oberfläche: