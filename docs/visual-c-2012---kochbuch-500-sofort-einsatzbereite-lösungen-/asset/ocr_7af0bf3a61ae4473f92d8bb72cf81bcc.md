Den Standarddrucker erkennen Sie in der Systemsteuerung an einem kleinen Häkchen:

![](bbox=[0.11, 0.16, 0.88, 0.23])

# Bemerkung

Möchten Sie überprüfen, ob der aktuell gewählte Drucker gleichzeitig auch der Systemstandard-Drucker ist, können Sie dies mit Hilfe der Eigenschaft IsDefaultPrinter tun.

```
if (printDocument1.PrinterSettings.IsDefaultPrinter)
{
 ...
```

# R323 Den Windows Standard-Drucker ändern

Soll der Drucker nicht nur innerhalb Ihrer .NET-Anwendung geändert werden (z.B. für das Drucken per Web-Browser oder OLE-Automation), müssen Sie schon auf die API zurückgreifen, die .NET-Klassen wirken sich nicht auf die Systemeinstellungen aus.

# Oberfläche

Nur ein Windows Form und eine ComboBox zur Anzeige der vorhandenen Drucker.

# Quelltext

```
...
using System.Drawing.Printing;
using System.Runtime.InteropServices;

public partial class Form1 : Form
{
    Die API-Funktion einbinden:
    [DllImport("Winspool.drv")]
    private static extern bool SetDefaultPrinter(string printername);

    ComboBox mit den Namen der verfügbaren Drucker füllen und Standarddrucker markieren:
    private void Form1_Load(object sender, EventArgs e)
    {
        foreach (string Printername in PrinterSettings.InstalledPrinters)
            comboBox1.Items.Add(Pintername);
    }
```