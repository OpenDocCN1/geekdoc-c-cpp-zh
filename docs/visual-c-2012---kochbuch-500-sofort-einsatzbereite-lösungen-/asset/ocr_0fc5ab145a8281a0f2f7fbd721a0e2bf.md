# R135 Dokumente in Silverlight drucken

Lange vermisst und seit Version 4 endlich integriert, stellt Silverlight neben vielen anderen nützlichen Features auch eine Druckfunktion bereit, die zumindest die grundlegenden Anforderungen an eine sinnvolle Ausgabe umfasst.

# Oberfläche

Erstellen Sie eine neue Silverlight-Anwendung und fügen Sie dem Projekt neben der obligatorischen MainPage.xaml noch eine Page1.xml und eine Page2.xml hinzu.

Beide Seiten werden wir direkt für die Ausgabe verwenden, fügen Sie zu Page1 zwei Label-Elemente und zu Page2 einige beliebige Controls hinzu.

MainPage sollte ungefähr folgendes Aussehen aufweisen:

![](bbox=[0.112, 0.392, 0.51, 0.57])

Zur Laufzeit werden wir die Eingaben in Page1 kopieren und dann Page1 ausdrucken.

# Quelltext

```
Der notwendige Namespace:
using System.Windows.Printing;
...
public partial class MainPage : UserControl
{
}
Für die Druckausgabe nutzen wir eine laufende Nummer, so können wir später die einzelnen Seiten auseinanderhalten:
int pagenumber;
Wir starten die Druckausgabe:
private void button1_Click(object sender, RoutedEventArgs e)
{
}
```