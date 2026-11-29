# BEISPIEL: Ausgabe der obigen Anweisungen

```
IsFontSmoothingEnabled: True
FontSmoothingType: 2 (1=Default, 2=ClearType)
FontSmoothingContrast: 1200
Academy Engraved LET
Aharoni
Arial
Arial Black
Angsana New
AngsanaUPC
Arabic Typesetting
Arial
Arial Black
Arial Narrow
Apricot
```

Die möglichen Werte für FontSmoothingType:

| Wert | Bedeutung |
|---|---|
| 1 | Standardschriftglättung. |
| 2 | ClearType-Schriftglättung. |

# Bildschirme

Dass mehr als ein Bildschirm möglich ist, hat sich sicher schon herumgesprochen. Das .NET-Framework bietet geeignete Möglichkeiten, die User-Konfiguration zu bestimmen, auch wenn es nicht ganz einfach ist, den Zusammenhang richtig zu interpretieren:

```
private void doToolStripMenuItem2_Click(object sender, EventArgs e)
{
    listBox1.Items.Add("MonitorCount: " + SystemInformation.MonitorCount.ToString());
    listBox1.Items.Add("MonitorsSameDisplayFormat: " +
    SystemInformation.MonitorsSameDisplayFormat.ToString());
    listBox1.Items.Add("PrimaryMonitorMaximizedWindowSize: " +
    SystemInformation.PrimaryMonitorMaximizedWindowSize.ToString());
    listBox1.Items.Add("PrimaryMonitorSize: " +
    SystemInformation.PrimaryMonitorSize.ToString());
    listBox1.Items.Add("ScreenOrientation: " +
    SystemInformation.ScreenOrientation.ToString());
    listBox1.Items.Add("VirtualScreen: " + SystemInformation.VirtualScreen.ToString());
    listBox1.Items.Add("WorkingArea: " + SystemInformation.WorkingArea.ToString());
}
```