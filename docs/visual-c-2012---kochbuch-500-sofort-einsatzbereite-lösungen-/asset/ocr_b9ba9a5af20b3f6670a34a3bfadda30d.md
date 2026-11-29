# # R348 Diverse Druckereigenschaften bestimmen

Wem die von den .NET-Klassen gelieferten Informationen immer noch nicht ausreichen, der kann sich auch mittels Windows Management Instrumentation (kurz WMI) informieren.

# ## Oberfläche

Einem Windows Form fügen Sie eine ListBox hinzu. Zusätzlich binden Sie noch einen Verweis auf die System.Management-Assembly ein.

# ## Quelltext

```
using System.Management;
public partial class Form1 : Form
{
    Mit dem Laden des Formulars erzeugen wir eine ManagementObjectSearcher-Instanz:
    private void Form1_Load(object sender, EventArgs e)
    {
        try
        {
            ManagementObjectSearcher mos = new ManagementObjectSearcher(
                "SELECT * FROM Win32_Printer"; // WHERE DEFAULT = 'True'
        }
        Alle Drucker werden als Collection zurückgegeben:
        foreach (ManagementObject mo in mos.Get())
        {
        }
        Name ausgeben:
        listBox1.Items.Add("DeviceID: " + mo["DeviceID"].ToString());
        Alle definierten Eigenschaften ausgeben:
        foreach (PropertyData pd in mo.Properties)
        {
            if (pd.Value != null)
            listBox1.Items.Add("
                + pd.Name + ", " +
                Convert.ToString(pd.Value));
        }
        catch (Exception ex)
        {
        }
    }
}
```

# ## Test

Je nach Druckeranzahl können einige Sekunden vergehen, bis die Anzeige erfolgt.