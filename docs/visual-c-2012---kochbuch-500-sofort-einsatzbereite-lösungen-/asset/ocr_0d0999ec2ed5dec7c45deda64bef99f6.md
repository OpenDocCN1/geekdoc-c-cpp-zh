# R330 Die physikalische Druckauflösung abfragen

Möchten Sie sich über die physikalische Druckauflösung des aktiven Druckers informieren, sollten Sie sich mit der Eigenschaft PrinterResolution auseinandersetzen.

# Oberfläche

Nur ein Windows Form und eine ListBox.

# Quelltext

```
using System.Drawing.Printing;

public partial class Form1 : Form
{
    private void Form1_Load(object sender, EventArgs e)
    {
        PrintDocument pd = new PrintDocument();
        ListBox1.Items.Add("Auflösung X: " + pd.DefaultPageSettings.PrinterResolution.X);
        ListBox1.Items.Add("Auflösung Y: " + pd.DefaultPageSettings.PrinterResolution.Y);
        ListBox1.Items.Add("Kind: " + pd.DefaultPageSettings.PrinterResolution.Kind);
    }
}
```

Die Rückgabewerte entsprechen Punkten pro Zoll (Dots per Inch; dpi).

Über die Kind-Eigenschaft können Sie folgenden Werte abrufen:

| Kind | Beschreibung |
|---|---|
| Custom | Benutzerdefinierte Auflösung |
| Draft | Auflösung in Entwurfsqualität |
| High | Hohe Auflösung |
| Low | Niedrige Auflösung |
| Medium | Mittlere Auflösung |

# Test

![](bbox=[0.11, 0.79, 0.55, 0.92])