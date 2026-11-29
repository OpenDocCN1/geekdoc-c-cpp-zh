Zu den Grundlagen der WIA siehe Rezept

+   ▶ R191 Die WIA-Library kennenlernen

# ## Oberfläche

Ein einfaches Windows-Form mit einer PictureBox und einem Timer, den Sie bitte auf einen nicht zu kleinen Wert einstellen (z.B. 10000 für 10 Sekunden).

> **HINWEIS:** Binden Sie zusätzlich die “Microsoft Windows Image Acquisition Library v2.0” in Ihr C#-Projekt ein (Projekt|Verweis hinzufügen|COM).

# ## Quelltext

Binden Sie für die Stream-Unterstützung den folgenden Namespace ein:

```
using System.IO;
...
public partial class Form1 : Form
{
}
```

Die Konstante für die Aufnahme von Bildern:

```
const string wiaCommandTakePicture = "{AF933CAC-ACAD-11D2-A093-00C04F72DC3C}";
```

Eine Referenz für das WIA-Gerät, in unserem Fall eine Webcam:

```
WIA.Device Camera;
```

```
...
```

Mit dem Laden des Formulars wählen wir zunächst das gewünschte Gerät aus. Sind mehrere Geräte vorhanden, wird ein Auswahldialog angezeigt, sonst wird automatisch das erste Gerät gewählt:

```
private void Form1_Load(object sender, EventArgs e)
{
    try
    {
        Camera = (new WIA.CommonDialog()).ShowSelectDevice();
    }
```

# ### Testen auf VideoDevice:

```
if (Camera1.Type == WIA.WiaDeviceType.VideoDeviceType)
    timer1.Enabled = true;
else
{
    MessageBox.Show("Keine Webcam vorhanden!");
    Application.Exit();
}
}
catch (Exception)
{
}
```