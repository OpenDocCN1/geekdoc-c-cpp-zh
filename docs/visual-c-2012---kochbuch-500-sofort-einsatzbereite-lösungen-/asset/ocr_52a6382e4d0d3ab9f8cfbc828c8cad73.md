Auch diese PageSetupDialog-Komponente können Sie mittels Document-Eigenschaft direkt an eine PrintDocument-Komponente binden, um die eingestellten Parameter automatisch zu übernehmen.

| Eigenschaft | Beschreibung |
|---|---|
| AllowMargins | ... aktiviert den Bereich "Ränder (mm)". |
| AllowOrientation | ... aktiviert den Bereich "Orientierung". |
| AllowPaper | ... aktiviert den Bereich "Papier". |
| AllowPrinter | ... aktiviert die Schaltfläche "Drucker...". |
| ShowHelp | ... aktiviert die Schaltfläche "Hilfe". |
| MinMargins | ... legt die minimalen Werte für die Ränder fest. |
| PageSettings PrinterSettings | Über diese Eigenschaften können Sie Standardwerte vorgeben bzw. die geänderten Werte abfragen. |

> HINWEIS: Über das Ereignis HelpRequest können Sie auf den Button Hilfe reagieren!

Doch wo viel Licht ist, da ist auch Schatten, ein kleiner Bug hat sich in die Komponente eingeschlichen, der allerdings nur in den lokalisierten Varianten von Visual Studio auftritt:

> HINWEIS: Die Werte der eingestellten Ränder stimmen nicht mit den Werten der Eigenschaft Margins überein (aus einem Zoll Vorgabewert werden in der Anzeige 10 Millimeter und aus diesen wiederum korrekte 0,39 Zoll). Eine fragwürdige Umrechnung.

Mit einem kleinen Workaround ist auch dieses Problem lösbar.

# Oberfläche

Ein Button, ein PageSetupDialog- und ein PrintDocument-Control sowie eine ListBox. Verknüpfen Sie PageSetupDialog und PrintDocument über die Document-Eigenschaft miteinander.

# Quelltext

```
public partial class Form1 : Form
{
   private void button1_Click(object sender, EventArgs e)
   {
   }
}
```

Je nach Systemeinstellung die Umrechnung vornehmen:

```
if (System.Globalization.RegionInfo.CurrentRegion.IsMetric)
{
   pageSetupDialog1.PageSettings.Margins.Left =
   (int)(pageSetupDialog1.PageSettings.Margins.Left * 2.54);
}
```