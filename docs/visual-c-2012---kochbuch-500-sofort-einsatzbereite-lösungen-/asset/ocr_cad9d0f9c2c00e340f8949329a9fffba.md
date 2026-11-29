```
public partial class UserControl1 : UserControl
{
}
Einen Timer instanzieren:
System.Timers.Timer timer = new System.Timers.Timer(1000);
Die Drehwinkel der Zeiger festlegen:
public UserControl1()
{
    InitializeComponent();
    sec.Angle = DateTime.Now.Second * 6;
    min.Angle = DateTime.Now.Minute * 6;
    hour.Angle = (DateTime.Now.Hour * 30) + (DateTime.Now.Minute * 0.5);
}
Wenn wir uns im Laufzeitmode befinden, wird der Timer gestartet:
if (LicenseManager.UsageMode != LicenseUsageMode.Designtime)
{
    timer.Elapsed += timer_Elapsed;
    timer.Enabled = true;
}
Hier aktualisieren wir die Uhrzeit:
void timer_Elapsed(object sender, System.Timers.ElapsedEventArgs e)
{
    this.Dispatcher.Invoke(Action(() =>
    {
        sec.Angle = DateTime.Now.Second * 6;
        min.Angle = DateTime.Now.Minute * 6;
        hour.Angle = (DateTime.Now.Hour * 30) + (DateTime.Now.Minute * 0.5);
    }));
}
}
```

Schließen Sie nachfolgend das WPF-Benutzersteuerelement und kompilieren Sie die Anwendung, dies stellt sicher, dass Sie im nächsten Schritt auch Zugriff auf das Control haben.

# Oberfläche (Windows Forms)

Öffnen Sie nun Form1 und fügen Sie dem Formular ein ElementHost-Control hinzu. Über das Aufgabenmenü des Controls können Sie jetzt bequem das gewünschte WPF-Benutzersteuerelement, das wir gerade entworfen haben, hinzufügen: