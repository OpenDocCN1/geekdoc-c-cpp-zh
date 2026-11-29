
![](img/cc7b4a86a9b6699ba9158d9ee72abf38_487_0.png)

Ein Klick auf einen der Beispieleinträge lässt die App zur Detailseite springen, andernfalls erscheint eine Liste mit den Fundstellen:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_487_1.png)

# Erweiterungen

Möchten Sie aus Ihrer App heraus direkt das Such-Panel anzeigen, ist auch dies kein Problem. Nutzen Sie dazu einfach die folgende Methode:

```
using Windows.ApplicationModel.Search;
...
private void Button_Click_2(object sender, RoutedEventArgs e)
{
    SearchPane.GetForCurrentView().Show("E");
}
```

HINWEIS: Sie können, müssen aber nicht, einen initialen Suchtext übergeben.

## R158 Das Einstellungen-Panel verwenden

Nach den Richtlinien für Modern UI-Apps sollten Einstellungen für Ihre Apps über das Einstellungen-Panel (Settings-Dialog im CharmBar) vorgenommen werden. Die folgende Abbildung zeigt die möglichen Einstellungen für die Mail-App von Microsoft:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_488_0.png)

Wie Sie sehen, werden an dieser Stelle nur HyperlinkButtons angezeigt, CheckBoxen, TextBoxen etc. müssen über einen extra Dialog dargestellt werden.

Und damit sind wir auch schon beim ersten Problem angelangt. Statt einer Vollbildansicht sollen die eigentlichen Optionen, die über obige Hyperlinks verfügbar sind, ebenfalls im CharmBar bzw. einem eigenen Flyout angezeigt werden. Leider steht Ihnen ein derartiges Control in C#/XAML nicht direkt zur Verfügung. Wer viel Zeit investieren will, kann die Flyout-Funktionalität mit einer Animation und einem Popup selbst programmieren, blieb noch der Back-Button, die Farbgestaltung, die Reaktion auf Größenänderungen ...

Sie sehen schon, es gibt sicher eine einfachere Lösung. Diese finden Sie in Form des Callisto-Projekts, einer Library, die zusätzliche UI-Controls für Store-Apps zur Verfügung stellt:

LINK: https://github.com/timheuer/callisto

Dass wir auch damit nicht ganz ohne Code auskommen werden, zeigt Ihnen das vorliegende Rezept, bei dem wir Einstellungsdaten über den Live-Account des Users auch über mehrere Geräte hinweg synchronisieren wollen.

## Oberfläche (Allgemein)

Erstellen Sie zunächst eine einfache Store-App und fügen Sie dem Projekt per NuGet das bereits erwähnte Callisto-Toolkit hinzu:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_489_0.png)

Nachfolgend sollte unter den Verweisen die Callisto-Library auftauchen.

## Oberfläche (UserControl.xaml)

Bevor wir uns in den Untiefen der C#-Programmierung verlieren, erstellen wir zunächst noch ein UserControl, das alle Controls aufnimmt, die später in unserem Einstellungsdialog erscheinen sollen. Selbstverständlich können Sie auch mehrerer UserControls erzeugen und damit auch mehrere Einstellungsseiten realisieren.

```
<UserControl
...
d:DesignWidth="400" Loaded="UserControl_Loaded_1" Unloaded="UserControl_Unloaded_1">
...
Die Controls ordnen Sie sinnvollerweise in einem ScrollViewer an, so können auch dann alle Controls angezeigt werden, wenn die vertikale Auflösung nicht für die Darstellung aller Controls reicht.
<ScrollViewer VerticalScrollBarVisibility="Auto" Margin="0,0,0,-97">
Wir stapeln die restlichen Controls (Sie können auch ein Grid verwenden):
<StackPanel>
Zwei Beispiele für True/False-Aussagen:
<ToggleSwitch Name="ToggleSwitch1">JPEGs anzeigen</ToggleSwitch>
<ToggleSwitch Name="ToggleSwitch2">BMPs anzeigen</ToggleSwitch>
Eine TextBox für Texteingaben, die synchronisiert werden:
<TextBox Text="Style={StaticResource BasicTextStyle}" HorizontalAlignment="Left" Margin="6" TextWrapping="Wrap" Text="TextBlock" />
<TextBlock Name="TextBox1" Width="200" HorizontalAlignment="Left" Margin="6"/>
<TextBox Style="{StaticResource BasicTextStyle}" HorizontalAlignment="Left" Margin="6" Text="TextBox" />
Eine TextBox für Texteingaben, die nicht synchronisiert werden:
<TextBox Name="TextBox2" Width="200" HorizontalAlignment="Left" Margin="6"/>
Mit dieser Schaltfläche werden die Defaultwerte wieder hergestellt:
<Button HorizontalAlignment="Center" Margin="0,50,0,0" Click="Button_Click_1">Default-Wertes</Button>
<StackPanel>
<ScrollViewer>
</ScrollViewer>
</StackPanel>
```

Das Ergebnis sehen Sie in der Laufzeitansicht.

## Oberfläche(BasicPage1.xaml)

In der Standardseite unserer App zeigen wir die Einstellungen lediglich an, die Controls sind deshalb für die direkte Eingabe gesperrt:

```
...
<StackPanel>
<ToggleSwitch Name="ToggleSwitch1" IsEnabled="False">
 JPEGs anzeigen</ToggleSwitch>
<ToggleSwitch Name="ToggleSwitch2" IsEnabled="False">
 BMPs anzeigen</ToggleSwitch>
<TextBlock Style="{StaticResource BaseTextStyle}" HorizontalAlignment="Left"
 Margin="6" Text="Textoption (global):"></TextBlock>
<TextBox Name="TextBox1" Width="200" HorizontalAlignment="Left" Margin="6"
 IsEnabled="False"/>
<TextBlock Style="{StaticResource BaseTextStyle}" HorizontalAlignment="Left"
 Margin="6" Text="Textoption (local):"></TextBlock>
<TextBox Name="TextBox2" Width="200" HorizontalAlignment="Left" Margin="6"
 IsEnabled="False"/>
</StackPanel>
...
```

## Quelltext (App.xaml.cs)

Mit dem Start der App müssen wir uns zunächst darum kümmern, dass entsprechende Einträge in das Einstellungen-Panel aufgenommen werden.

```
...
sealed partial class App : Application
[
...
```

Dies geschieht über das CommandsRequested-Ereignis, das wir unterstützen müssen:

```
SettingsPane.GetForCurrentView().CommandsRequested += App_CommandsRequested;
}
```

Hier unsere dazugehörige Ereignismethode:

```
void App_CommandsRequested(SettingsPane sender,
 SettingsPaneCommandsRequestedEventArgs args)
{
```

Über das args.Request-Objekt werden App-spezifische ApplicationCommands zur Verfügung gestellt:

```
args.Request.ApplicationCommands.Add(new SettingsCommand("MyConfig",
"App konfigurieren", new UICommandInvokedHandler(ExecuteCommand));
args.Request.ApplicationCommands.Add(new SettingsCommand("MyAbout",
"Info über ...", new UICommandInvokedHandler(ExecuteCommand)));
}
```

Jedes Command verfügt über eine ID, die Beschriftung im Einstellungen-Panel, sowie eine Referenz auf die verknüpfte Methode.

Klickt der Nutzer im Einstellungen-Panel auf einen der neu erzeugten Einträge, wird die folgende Methode in unserer App aufgerufen:

```
private void ExecuteCommand(UICommand command)
{
}
```

Hier kommt erstmals das Callisto-Toolkit zum Einsatz, es stellt die Klasse SettingsFlyout zur Verfügung:

```
SettingsFlyout flyout = new SettingsFlyout();
```

Die Farbe der Kopfzeile bestimmen:

```
flyout.HeaderBrush = new SolidColorBrush(Colors.Blue);
```

Die Hintergrundfarbe bestimmen:

```
flyout.Background = new SolidColorBrush(Colors.White);
```

Die Breite des Flyouts bestimmen (346 oder 646 Pixel):

```
flyout.FlyoutWidth = SettingsFlyout.SettingsFlyoutWidth.Narrow; // Wide;
```

Ein Logo einblenden, um eine Verwechslung mit den Windows-Einstellungen zu vermeiden:

```
flyout.SmallLogoImageSource = new BitmapImage(
new Uri("ms-appx:///Assets/SmallLogo.png"));
```

Anhand der Command-ID können wir ermitteln, welchen der neuen Menüpunkte der Nutzer angeklickt hat:

```
switch (command.Id.ToString())
{
case "MyAbout":
```

Den Inhalt des Flyouts festlegen (mit dem UserControl):

```
flyout.Content = new MyUserControl2();
```

Die Beschreibung in der Kopfzeile festlegen:

```
flyout.HeaderText = "Info über ...";
break;
case "MyConfig":
flyout.Content = new MyUserControl1();
flyout.HeaderText = "Einstellungen";
break;
}
```

Und zum Finale das Flyout anzeigen:
```
flyout.IsOpen = true;
 ... )
```

HINWEIS: Um das Ausblenden müssen wir uns nicht kümmern, verliert das Flyout den Fokus, wird es automatisch geschlossen.

## Quelltext (MyUserControl1.xaml.cs)

Doch damit haben wir lediglich das UserControl mit seinen Eingabe-Controls angezeigt. Wir müssen aber auch etwas Logik im UserControl hinterlegen, sonst passiert – wie im entsprechenden Microsoft-Beispiel – nichts.

...

```
... public sealed partial class MyUserControl : UserControl {
```

Zwei Instanzen für lokale und per Web synchronisierte Einstellungen:

```
ApplicationDataContainer roamingdata = ApplicationData.Current.RoamingSettings; ApplicationDataContainer localdata = ApplicationData.Current.LocalSettings;
```

Mit dem Laden des Controls lesen wir zunächst die aktuellen Einstellungen in die UI-Controls ein:

```
private void UserControl_Loaded(object sender, RoutedEventArgs e)
{
 if (roamingdata.Values["ToggleSwitch1"] != null)
 ToggleSwitch1.IsOn = (bool)roamingdata.Values["ToggleSwitch1"];
 if (roamingdata.Values["ToggleSwitch2"] != null)
 ToggleSwitch2.IsOn = (bool)roamingdata.Values["ToggleSwitch2"];
 if (roamingdata.Values["TextBox1"] != null)
 TextBox1.Text = (string)roamingdata.Values["TextBox1"];
 if (localdata.Values["TextBox2"] != null)
 TextBox2.Text = (string)localdata.Values["TextBox2"];
}
```

Beim Entladen des UserControls sichern wir die Einstellungen:

```
private void UserControl_Unloaded(object sender, RoutedEventArgs e)
{
 {
```

Einige werden als RoamingSettings abgelegt und können deshalb zwischen einzelnen Geräten synchronisiert werden:

```
roamingdata.Values["ToggleSwitch1"] = ToggleSwitch1.IsOn;
 roamingdata.Values["ToggleSwitch2"] = ToggleSwitch2.IsOn;
 roamingdata.Values["TextBox1"] = TextBox1.Text;
```
