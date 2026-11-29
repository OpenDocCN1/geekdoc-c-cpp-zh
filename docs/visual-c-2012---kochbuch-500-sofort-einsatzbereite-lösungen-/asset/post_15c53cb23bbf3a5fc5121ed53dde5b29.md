
```
Der Ereignishandler:
void tim_Tick(object sender, object e)
{
}
ProgressBar aktualisieren und gegebenenfalls die App beenden:
ProgressBar1.Value += 1;
if (ProgressBar1.Value == ProgressBar1.Maximum)
{
    tim.Stop();
    Application.Current.Exit();
}
}
Timer starten:
private void Button_Click_2(object sender, RoutedEventArgs e)
{
    tim.Start();
}
Timer stoppen:
private void Button_Click_3(object sender, RoutedEventArgs e)
{
    tim.Stop();
}
}
```

### Test

Nach dem Programmstart klicken Sie einfach auf Start und warten 60 Sekunden, bis sich die App beendet.

![img/cc7b4a86a9b6699ba9158d9ee72abf38_554_0.png]

## R175 Die aktuelle Bildschirmauflösung ermitteln

Auch wenn mit Layouts gearbeitet wird, stellt die Bildschirmauflösung für den Programmierer eine sehr wichtige Information dar, lassen sich doch so Grafiken gezielt anzeigen oder Steuerelemente ausblenden (nicht alles, was bei 1024x768 sinnvoll ist, muss bei 2560x1440 Pixeln noch gut aussehen).

Wir zeigen Ihnen, wie Sie die Bildschirmauflösung in Ihrer App bestimmen und dabei auch auf Änderungen reagieren können.

### Oberfläche

Eine einfache App, auf der Startseite platzieren Sie zwei TextBlock-Controls:

```
...
<StackPanel Margin="120,50,50,0" Name="MainStack">
<!--- HIER STEHT IHR CODE --->
<TextBlock Name="TextBlock1" Style="{StaticResource BasicTextStyle}" />
<TextBlock Name="TextBlock2" Style="{StaticResource BasicTextStyle}" />
</StackPanel>
...
```

### Quelltext

Mit dem Laden der Seite ermitteln wir die Bildschirmabmessungen:

```
...
public sealed partial class BasicPage1 : Bildschirmauflösung.Common.LayoutAwarePage
{
    public BasicPage1()
    {
        this.InitializeComponent();
        TextBlock1.Text = "Breite: " + Window.Current.Bounds.Width + " Pixel";
        TextBlock2.Text = "Höhe: " + Window.Current.Bounds.Height + " Pixel";
    }
}
```

Zur Sicherheit installieren wir noch einen Handler, der auf Größenänderungen reagiert:

```
Window.Current.SizeChanged += Current_SizeChanged;
```

Der Ereignishandler:

```
void Current_SizeChanged(object sender, Windows.UI.Core.WindowSizeChangedEventArgs e)
{
    TextBlock1.Text = "Breite: " + Window.Current.Bounds.Width + " Pixel";
    TextBlock2.Text = "Höhe: " + Window.Current.Bounds.Height + " Pixel";
}
...
```

### Test

Nach dem Start dürfen Sie die erwartete Anzeige entsprechend Ihrer Bildschirmauflösung erhalten, aber versuchen Sie jetzt mal die App anzudocken:

![img/cc7b4a86a9b6699ba9158d9ee72abf38_556_0.png]

Tja, alles was Sie ermitteln können, sind die Abmessungen Ihres zentralen Fensters, und diese ändern sich nun mal beim Andocken der App. Direktem Zugriff auf die Systemeinstellungen haben Sie aus der App heraus nicht.

## R176 Auf ein Touch-Eingabegerät testen

Store Apps sind grundsätzlich auf die Verwendung eines Touch-Eingabegeräts vorbereitet, in einigen Fällen ist es aber für den Programmierer von Interesse zu wissen, ob auch ein derartiges Eingabegerät vorliegt, um beispielsweise das Programmverhalten besser darauf einzustellen (z.B. größere Schaltflächen, eingeblendete Zusatzbefehle etc.).

Unser Rezept zeigt Ihnen, wie Sie mit Hilfe der Klasse PointerDevice an die gewünschte Information kommen.

### Oberfläche

Wir beschränken uns auf eine triviale App, in deren Startseite ein TextBlock die gewünschte Information anzeigt.

```
<ScrollViewer VerticalScrollBarVisibility="Auto" HorizontalScrollBarVisibility="Auto"
Grid.Row="1" ZoomMode="Disabled">
<StackPanel Margin="120,50,50,0" Name="MainStack">
<TextBlock Name="TextBlock1" Style="{StaticResource HeaderTextStyle}">
Touch-Eingabegerät vorhanden!</TextBlock>
</StackPanel>
</ScrollViewer>
```

### Quelltext

Zunächst müssen wir einen weiteren Namespace einbinden:

```
using Windows.Devices.Input;
...
```

Wir fragen die von GetPointerDevices zurückgegebenen Collection per LINQ ab. Kriterium ist der gesuchte PointerDeviceType. Zwecks besserer Wiederverwendbarkeit verpacken wir das Ganze in eine kleine Hilfsfunktion:

```
private bool IsTouchDevice()
{
    return PointerDevice.GetPointerDevices().Any(
    p => p.PointerDeviceType == PointerDeviceType.Touch);
}
```

Im Konstruktor der Seite nutzen wir obige Funktion, um den TextBlock ein- bzw. auszublenden:

```
public BasicPage1()
{
    this.InitializeComponent();
    if (IsTouchDevice())
        TextBlock1.Visibility = Windows.UI.Xaml.Visibility.Visible;
    else
        TextBlock1.Visibility = Windows.UI.Xaml.Visibility.Collapsed;
}
```

### Test

Starten Sie die App auf einem Standard-PC, dürfte der TextBlock mit der Beschreibung "Touch-Eingabegerät vorhanden!" nicht zu sehen sein. Wer keinen Touch-Bildschirm oder ein Tablet zur Verfügung hat, kann sich mit dem in Visual Studio verfügbaren Simulator behelfen. Dieser meldet sofort ein vorhandenes Touchgerät.

> **HINWEIS:** Ist der Simulator geöffnet und Sie starten die App auf dem "normalen" PC, wird auch eine Touch-Device angezeigt. Schließen Sie also in jedem Fall den Simulator, wenn Sie ihn nicht mehr benötigen.

### Bemerkung

Auf einem Desktop-PC sollte normalerweise eine Maus verfügbar sein. Deren Existenz bzw. der Rückschluss auf einen PC lässt sich wie folgt prüfen:

```
private bool IsMouseDevice()
{
    return PointerDevice.GetPointerDevices().Any(
        p => p.PointerDeviceType == PointerDeviceType.Mouse);
}
```

Alternativ können Sie auch auf einen Eingabestift prüfen:

```
private bool IsPenDevice()
{
    return PointerDevice.GetPointerDevices().Any(
        p => p.PointerDeviceType == PointerDeviceType.Pen);
}
```

## R177 Prüfen, ob eine Tastatur angeschlossen ist

Hat es Ihre App mit einem reinen Tablet zu tun, ist im Normalfall keine physische Tastatur angeschlossen. Allerdings können Sie sich nicht voll darauf verlassen, es gibt mittlerweile

- andockbare Tastaturen,
- USB-Tastaturen
- und Bluetooth-Tastaturen,

die jederzeit an ein Tablet angeschlossen werden können. Ob dies der Fall ist, lässt sich mit einem Dreizeiler herausfinden:

```
using Windows.Devices.Input;
...
    KeyboardCapabilities kc = new KeyboardCapabilities();
    Debug.WriteLine(kc.KeyboardPresent);
...
```

## R178 Die virtuelle Tastatur richtig einsetzen

Für den von den Windows Forms kommenden Umsteiger dürften sich bei Verwendung der TextBox einige Aha-Erlebnisse einstellen. Auf den ersten Blick nicht ersichtlich, bietet die TextBox in den Apps einen erweiterten Funktionsumfang, der auf die Touch-Unterstützung zielt.

Entwickeln und nutzen Sie Ihre Apps auf einem normalen Desktop-PC, werden Sie bei der TextBox keinen Unterschied zu den aus den .NET-Anwendungen bekannten TextBoxen erkennen. Ganz anders aber ist das Verhalten, wenn Sie ein Tablet mit Toucheingabe oder den Simulator verwenden. Hier wird beim Fokusraum eine zusätzliche virtuelle Tastatur eingeblendet, die überhaupt erst eine Texteingabe ermöglicht:

![img/cc7b4a86a9b6699ba9158d9ee72abf38_559_0.png]

Je nach Einsatzzweck können Sie diese Tastatur auch anpassen. Nutzen Sie dafür die InputScope-Eigenschaft, die Sie allerdings nur recht umständlich setzen können:

```
<TextBox Text="Eingabetext">
    <TextBox.InputScope>
        <InputScope>
            <InputScope.Names>
                <InputScopeName NameValue="Number"/>
            </InputScope.Names>
        </InputScope>
    </TextBox.InputScope>
</TextBox>
```

Für deutsche Apps sind folgende Werte relevant:

- Url
- EmailSmtpAddress
- Number
- TelephoneNumber
- Search
- AlphanumericHalfWidth
- AlphanumericFullWidth

Die virtuelle Tastatur für Zahleneingaben:

![img/cc7b4a86a9b6699ba9158d9ee72abf38_560_0.png]

Die virtuelle Tastatur für E-Mail-Adresseingaben:

![img/cc7b4a86a9b6699ba9158d9ee72abf38_560_1.png]

> **HINWEIS:** Das Setzen dieser Eigenschaft hat keinen Einfluss auf die zulässigen Werte in der `TextBox`, es wird lediglich die virtuelle Tastatur angepasst, um das Filtern der Tastatureingaben müssen Sie sich nach wie vor selbst kümmern.

## R179 Prüfen, ob eine Internetverbindung verfügbar ist

Ist Ihre App auf eine bestehende Verbindung ins Internet angewiesen, sollte Sie auch eine entsprechende Prüfung in Ihre Anwendung aufnehmen. Da sich der Verbindungsstatus jederzeit ändern kann, bietet es sich an, per Ereignis auf Änderungen zu reagieren. Wie dies alles in WinRT realisiert ist, zeigt Ihnen das folgende Rezept.

### Oberfläche

Entwerfen Sie eine einfache App, die Startseite sollte einen `TextBlock` enthalten, den wir je nach Verbindungsstatus ein- bzw. ausblenden.
