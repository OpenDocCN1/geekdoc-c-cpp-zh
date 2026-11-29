
Die Videoaufnahme erfolgt nach dem gleichen Muster:

```
private async void Button_Click_3(object sender, RoutedEventArgs e)
{
}
```

Interface erzeugen:

```
CameraCaptureUI capUI = new CameraCaptureUI();
```

Optionen einstellen:

```
capUI.VideoSettings.AllowTrimming = true;
capUI.VideoSettings.MaxDurationInSeconds = 30;
capUI.VideoSettings.Format = CameraCaptureUIVideoFormat.Wmv;
```

Video aufnehmen:

```
StorageFile file = await capUI.CaptureFileAsync(CameraCaptureUIMode.Video);
```

Falls vorhanden laden und anzeigen:

```
if (file != null)
{
    MediaElement1.Source = new Uri(file.Path);
    MediaElement1.Play();
}
```

**HINWEIS:** Ist eine Maximallänge festgelegt (*MaxDurationInSeconds*), müssen Sie die Schnittoptionen freischalten. In diesem Fall hat der Nutzer die Möglichkeit, aus dem Videostream einen Bereich herauszuschneiden, der maximal die vorgegebene Länge aufweist.

## Test

Nach dem ersten Start und dem Klick auf eine der Tasten werden Sie zunächst von der obligatorischen Sicherheitsabfrage "genervt":

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_578_0.png)

Danach befinden Sie sich im Kamera-Interface, das von WinRT bereitgestellt wird. Legen Sie gegebenenfalls weitere Aufnahmeoptionen fest, die vom angeschlossenen Gerät und dessen Treiber abhängen:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_579_0.png)

Hier haben Sie ebenfalls die Möglichkeit, nach der Aufnahme Bildausschnitte (nur Foto) oder Videoausschnitte festzulegen.

Haben Sie das aufgenommene Bild bzw. das Video mit OK übernommen, wird es auch in der App angezeigt.

Doch wo werden die Dateien eigentlich abgelegt? Hier hilft ein Blick in den App-Daten-Ordner, speziell in das TempState-Verzeichnis:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_579_1.png)

## Bemerkung

Eine umfassende Fehlerprüfung beim Aufruf obiger Funktionen ist sicher nicht verkehrt. Verhindert der Nutzer beispielsweise den Zugriff auf die Kamera, wird ein Laufzeitfehler ausgelöst.

## R185 Bilder/Videos mit eigenem Userinterface aufnehmen

Sind Sie bei diesem Rezept angekommen, ist Ihnen die in R184 vorgestellte Lösung vermutlich zu trivial und nicht flexibel genug. Dass Sie auch Bilder bzw. Videos ohne WinRT-Dialoge aufnehmen können, wollen wir Ihnen jetzt zeigen.

Interessant ist in diesem Fall aber vor allem ein recht unscheinbares Control namens CaptureElement. Entgegen der Vermutung ist dieses nicht für die Aufnahme zuständig, sondern dient quasi als Kontrollbildschirm, d.h., es wird das aktuell aufgenommene Bild/Video wiedergegeben. Anders ist allerdings eine sinnvolle Verwendung der Kamera auch kaum denkbar, wie soll der Nutzer sonst kontrollieren, was gerade aufgenommen wird?

### Oberfläche

Wie auch im Rezept R184 benötigen wir einige Schaltflächen für die Aufnahme, sowie ein Image und ein MediaElement für die Wiedergabe der aufgenommenen Daten.

```
<StackPanel Margin="120,50,80,0" Name="MainStack" VerticalAlignment="Top">
    <StackPanel Orientation="Horizontal">
        <Button Name="btnFoto" Click="btnFoto_Click" >Bildaufnahme File</Button>
        <Button Name="btnFoto2" Click="btnFoto2_Click" >Bildaufnahme Stream</Button>
        <Button Name="btnStartVideo" Click="btnStartVideo_Click" >
            Videoaufnahme Start</Button>
        <Button Name="btnStopVideo" Click="btnStopVideo_Click" >
            Videoaufnahme Stop</Button>
        <ComboBox Name="ComboBox1" Width="300" />
    </StackPanel>
    <StackPanel Orientation="Horizontal">
        <Image Name="Image1" Width="300" Height="300" />
        <MediaElement Name="MediaElement1" Width="300" Height="300" />
        <CaptureElement Name="CaptureElement1" Width="300" Height="300" />
    </StackPanel>
    <MediaElement Name="MediaElement1" />
</StackPanel>
```

Ganz nebenbei werden Sie an dieser Stelle auch mit einem "Problemchen" konfrontiert: der PC (bzw. das Tablet) auf dem die App läuft kann mehr als eine Kamera besitzen. Sie müssen also auch noch für eine Auswahlmöglichkeit sorgen. Im vorliegenden Beispiel verwenden wir dazu eine ComboBox. Last, but not least fügen Sie noch ein CaptureElement ein, die Bedeutung hatten wir ja schon beschrieben.

Ihre App muss weiterhin über folgende Funktionen verfügen, die Sie bitte in der Datei Package.appxmanifest freischalten:

- [x] Dokumentenbibliothek
- [ ] Unternehmensauthentifizierung
- [x] Internet (Client)
- [ ] Internet (Client und Server)
- [ ] Speicherort
- [x] Mikrofon
- [x] Musikbibliothek
- [ ] Bildbibliothek
- [ ] Private Netzwerke (Client und Server)
- [ ] Näherung
- [ ] Wechselspeichergeräte
- [ ] Freigegebene Benutzerzertifikate
- [x] Videobibliothek
- [x] Webcam

### Quelltext

Sie sehen schon, die Liste der zusätzlichen Namespaces deutet auf etwas umfangreicheren Quellcode hin:

```
using Windows.Media.Capture;
using Windows.Storage;
using Windows.Devices.Enumeration;
using Windows.UI.Popups;
using Windows.Media.MediaProperties;
using Windows.UI.Xaml.Media.Imaging;
using Windows.Storage.Streams;
...
public sealed partial class BasicPage1 : RecordVideo_UI.Common.LayoutAwarePage
{
}
```

Wir verwalten ein zentrales MediaCapture-Objekt, über das die Aufnahme gesteuert wird:

```
MediaCapture mc = null;
```

Wird ein Video gespeichert, merken wir uns beim Aufnehmen den Dateinamen, wir benötigen diesen dann für die Wiedergabe:

```
string videofilename = "";
```

Mit dem Laden der Seite lesen wir zunächst die Liste der möglichen Kameras aus, um diese in der ComboBox anzuzeigen:

```
private async void pageRoot_Loaded(object sender, RoutedEventArgs e)
{
    DeviceInformationCollection devinfo = await
    DeviceInformation.FindAllAsync(DeviceClass.VideoCapture);
```

```
if (devinfo.Count < 1)
{
```

Ist keine Kamera vorhanden, sperren wir die Aufnahmetasten:

```
btnFoto.IsEnabled = false;
btnStartVideo.IsEnabled = false;
return;
}
```

### Füllen der ComboBox:

```
foreach (var dev in devinfo)
ComboBox1.Items.Add(dev.Name);
}
```

Wir wollen ein Foto "schießen", in diesem Fall nutzen wir eine Datei als Zwischenspeicher:

```
private async void btnFoto_Click(object sender, RoutedEventArgs e)
{
try
{
int camid = 0;
```

### Welche Kamera wurde ausgewählt:

```
if (ComboBox1.Items.Count > 1) // mehr als eine Cam da
camid = ComboBox1.SelectedIndex;
```

### Eine Datei im Temp-Ordner der App erzeugen:

```
StorageFile file = await
ApplicationData.Current.TemporaryFolder.CreateFileAsync("Bild.jpg",
CreationCollisionOption.GenerateUniqueName);
```

### Das MediaCapture-Objekt instanzieren:

```
mc = new MediaCapture();
```

### Die Grundeinstellungen festlegen, d.h. welches Gerät wird genutzt:

```
MediaCaptureInitializationSettings mcsettings = new
MediaCaptureInitializationSettings();
DeviceInformationCollection devinfo = await
DeviceInformation.FindAllAsync(DeviceClass.VideoCapture);
mcsettings.VideoDeviceId = devinfo[camid].Id;
```

### Gerät initialisieren:

```
await mc.InitializeAsync(mcsettings);
```

### Wir müssen die Bildparameter bestimmen:

```
ImageEncodingProperties improp = new ImageEncodingProperties();
improp.Width = 800;
improp.Height = 600;
improp.Subtype = "JPEG";
```

Und schon können wir das Bild in der obigen Datei speichern:

```
await mc.CapturePhotoToStorageFileAsync(improp, file);
```

Die Anzeige dient lediglich der Kontrolle:

```
Image1.Source = new BitmapImage(new Uri(file.Path));
}
catch (Exception ex)
{
}
```

Dass nicht unbedingt eine Datei erzeugen müssen, zeigt die folgenden Routine:

```
private async void btnFoto2_Click(object sender, RoutedEventArgs e)
{
    try
    {
        int camid = 0;
        if (ComboBox1.Items.Count > 1) // mehr als eine Cam da
            camid = ComboBox1.SelectedIndex;
        mc = new MediaCapture();
        MediaCaptureInitializationSettings mcsettings = new
            MediaCaptureInitializationSettings();
        DeviceInformationCollection devinfo =
            await DeviceInformation.FindAllAsync(DeviceClass.VideoCapture);
        mcsettings.VideoDeviceId = devinfo[camid].Id;
        await mc.InitializeAsync(mcsettings);
        ImageEncodingProperties improp = new ImageEncodingProperties();
        improp.Width = 800;
        improp.Height = 600;
        improp.Subtype = "JPEG";
    }
```

In diesem Fall nutzen wir einen InMemoryAccessStream:

```
IRandomAccessStream stream = new InMemoryAccessStream();
await mc.CapturePhotoToStreamAsync(improp, stream);
```

Achtung: Nach der Aufnahme müssen wir den Zeiger des Streams wieder auf das erste Byte legen:

```
stream.Seek(0);
```

Jetzt können wir auch ein BitmapImage erzeugen und anzeigen:

```
BitmapImage bmi = new BitmapImage();
bmi.SetSource(stream);
Image1.Source = bmi;
}
catch (Exception ex)
{
}
