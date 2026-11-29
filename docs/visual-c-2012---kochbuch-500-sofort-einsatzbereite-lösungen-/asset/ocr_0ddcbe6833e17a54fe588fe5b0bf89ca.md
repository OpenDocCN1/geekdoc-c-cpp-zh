# R217 Systemereignisse auswerten

Neben den anwendungsorientierten Ereignissen sind für den Programmierer oft auch Systemereignisse von Interesse. Dazu zählen unter anderem:

+   - DisplaySettingsChanged
+   - DisplaySettingsChanging
+   - InstalledFontsChanged
+   - LowMemory
+   - PaletteChanged
+   - PowerModeChanged
+   - SessionEnded
+   - SessionEnding
+   - SessionSwitch
+   - TimeChanged

Alle diese Ereignisse können Sie komfortabel mit der SystemEvents-Klasse auswerten.

Sollte die gewünschte Botschaft nicht von der SystemEvents-Klasse unterstützt werden, bleibt Ihnen noch der Weg über die direkte Verarbeitung der Windows-Botschaften, wie es im Rezept

+   - ► R218 Windows Botschaften verarbeiten

beschrieben ist.

Unser Beispielprogramm wird sich darauf beschränken, auf den Standby-Modus zu reagieren. Hierbei handelt es sich um ein Problem, das häufig von Programmierern vernachlässigt wird, reagieren doch Timer etc. nach einem Suspend häufig nicht wie gewünscht. Ein anderes Problem sind geöffnete Dateien/Datenbanken, die bei einem Stromausfall recht schnell nicht mehr lesbar sind.

# Oberfläche

Wir brauchen lediglich ein Windows Form und eine ListBox.

# Quelltext

```
using Microsoft.Win32;
...
public partial class Form1 : Form
{
    public Form1()
    {
        InitializeComponent();
```