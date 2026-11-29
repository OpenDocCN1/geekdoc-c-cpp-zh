HINWEIS: Der PageSetup-Dialog zeigt nur ganzzahlige Werte an (so entstehen die Rundungsdifferenzen).

# R340 Das Windows-Drucker-Fenster anzeigen

Haben Sie einen umfangreichen Druckjob gestartet, kann es sinnvoll sein, das zugehörige Druckerfenster einzublenden, um den Nutzer über den Druckfortschritt zu informieren.

Über die Funktion SHInvokePrinterCommand der Shell-API steht Ihnen diese Funktionalität zur Verfügung.

# Oberfläche

Nur ein Windows Form und ein Button.

# Quelltext

```
using System.Drawing.Printing;
using System.Runtime.InteropServices;

public partial class Form1 : Form
{

Deklaration der API-Konstante:
public const uint PRINTACTION_OPEN = 0;

Einbinden der API-Funktion:
[DllImport("shell32.dll", CharSet = CharSet.Unicode)]
public static extern bool SHInvokePrinterCommand(IntPtr hwnd, UInt32 uAction,
    String lpBuf1, String lpBuf2, Int32 fModal);

private void button1_Click(object sender, EventArgs e)
{

Fenster für den Standard-Drucker anzeigen:
PrintDocument pd = new PrintDocument();
SHInvokePrinterCommand(this.Handle, PRINTACTION_OPEN,
    pd.PrinterSettings.PrinterName, "", 1);
}
}
```

# Test

Nach dem Start brauchen Sie nur auf den Button zu klicken, um das Fenster zu öffnen: