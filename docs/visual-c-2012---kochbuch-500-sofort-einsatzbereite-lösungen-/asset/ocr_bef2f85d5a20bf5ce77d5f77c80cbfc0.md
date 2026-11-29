# BEISPIEL: Ausgabe der obigen Anweisungen

```
MonitorCount: 2
MonitorsSameDisplayFormat: True
PrimaryMonitorDisplayFormat: True
PrimaryMonitorWorkArea: (X=0,Y=0,Width=1296, Height=1010)
PrimaryMonitorScreenSize: (Width=1296, Height=1024)
SecondaryMonitorScreenSize: (Width=1280, Height=1024)
VirtualScreen: (X=0,Y=0,Width=2960, Height=1050)
WorkingArea: (X=0,Y=0,Width=1280, Height=994)
```

Die oben ermittelten Informationen entsprechen folgender System-Konfiguration:

![](bbox=[0.12, 0.31, 0.62, 0.62])

Screen2: 1280 x 1024 Pixel, Screen2 1680 x 1050 Pixel

Weitere Informationen über die Bildschirme können Sie über die Screen-Klasse abrufen:

+   ► R209 Alles über den Bildschirm erfahren

# Netzwerk (User-Name, PC-Name ...)

Auch die wichtigsten Netzwerkinformationen lassen sich über die .NET-Klassen abrufen:

```
private void dToolStripMenuItem3_Click(object sender, EventArgs e)
{
    listBox1.Items.Add("ComputerName: " + SystemInformation.ComputerName.ToString());
    listBox1.Items.Add("MachineName: " + Environment.MachineName);
    listBox1.Items.Add("Network: " + SystemInformation.Network.ToString());
    listBox1.Items.Add("TerminalServerSession: " +
    SystemInformation.TerminalServerSession.ToString());
}
```