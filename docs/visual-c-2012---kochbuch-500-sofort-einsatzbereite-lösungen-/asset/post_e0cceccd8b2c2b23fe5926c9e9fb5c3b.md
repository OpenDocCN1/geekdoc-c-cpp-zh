
Der dazugehörige Ereigniscode:

```
private void Button_Click_2(object sender, RoutedEventArgs e)
{
    this.Frame.Navigate(typeof(BlankPage1));
}
private void Button_Click_3(object sender, RoutedEventArgs e)
{
    this.Frame.Navigate(typeof(BasicPage2));
}
```

## Oberfläche & Quellcode (BlankPage1)

Diese Seite verfügt über keinerlei VisualStateManager, Ansichtsänderungen werden nur per C#-Code umgesetzt.

Zunächst die Oberfläche:

```
<ScrollViewer VerticalScrollBarVisibility="Auto" HorizontalScrollBarVisibility="Auto"
           Grid.Row="1" ZoomMode="Disabled" >
    <StackPanel>
```

Wesentliches Element ist ein Frame-Control, in das wir zur Laufzeit, je nach Ansichtsmodus, unterschiedliche Seiten einblenden werden:

```
<Frame x:Name="frm1" Margin="10,50,80,0" MinHeight="200*" />
<Button Grid.Column="1" Content="Zurück" Margin="10,20,80,50"
        Style="{StaticResource TextButtonStyle}" Click="Button_Click_1" />
</StackPanel>
</ScrollViewer>
```

Der passende Ereigniscode:

Nach dem Öffnen der Seite BlankPage1 blenden wir zunächst im Frame die Seite Normalansicht ein¹ (Sie können auch ein Benutzersteuerelement verwenden):

```
protected override void OnNavigatedTo(NavigationEventArgs e)
{
    frm1.Navigate(typeof(Normalansicht));
}
```

Auf einen möglichen Ansichtswechsel reagieren wir mit dem SizeChanged-Ereignishandler:

```
private void Page_SizeChanged_1(object sender, SizeChangedEventArgs e)
{
}
```

Je nach Ansichtsmodus tauschen wir einfach den Inhalt des Frames aus:

```
Windows.UI.ViewManagement.ApplicationViewState vs =
Windows.UI.ViewManagement.ApplicationView.Value;
switch (vs)
{
    case Windows.UI.ViewManagement.ApplicationViewState.Snapped:
        frm1.Navigate(typeof(Andockt));
        break;
    case Windows.UI.ViewManagement.ApplicationViewState.Filled:
    case Windows.UI.ViewManagement.ApplicationViewState.FullScreenLandscape:
    case Windows.UI.ViewManagement.ApplicationViewState.FullScreenPortrait:
    default:
        frm1.Navigate(typeof(Normalansicht));
        break;
    }
```

Für den Rücksprung auf die Startseite genügt der folgende Aufruf:

```
private void Button_Click_1(object sender, RoutedEventArgs e)
{
    this.Frame.GoBack();
}
```

## Oberfläche (Andockt.xaml, Normalansicht.xaml)

Die Seite Andockt:

```
...
<Grid Background="LightBlue">
    <TextBlock Style="{StaticResource SubheaderTextStyle}" >Andockt</TextBlock>
</Grid>
...
```

Die Seite Normalansicht:

```
...
<Grid Background="Yellow">
    <TextBlock Style="{StaticResource HeaderTextStyle}" >Normalansicht</TextBlock>
</Grid>
...
```

> HINWEIS: Wir beschränken uns in diesem Fall auf unterschiedliche Hintergrundfarben und Schriftarten. Selbstverständlich können Sie hier auch zwei grundsätzlich unterschiedliche Seiten erstellen, die je nach Ansichtmodus eingeblendet werden.

## Oberfläche & Quellcode (BasicPage2)

Etwas einfacher haben wir es bei Verwendung eines VisualStateManagers.

Der Seiteninhalt:

```
<ScrollViewer Name="scrollViewer1" VerticalScrollBarVisibility="Auto"
    HorizontalScrollBarVisibility="Auto" Grid.Row="1" ZoomMode="Disabled"
    Background="Yellow" Margin="120,50,40,50">
<TextBlock Style="{StaticResource BodyTextStyle}">Mein Content ...</TextBlock>
</ScrollViewer>
```

Der schon vordefinierte VisualStateManager (dieser wird intern durch das Ereignis SizeChanged angesteuert):

```
<VisualStateManager.VisualStateGroups>
<VisualStateGroup>
<VisualState x:Name="FullScreenLandscape"/>
<VisualState x:Name="Filled"/>
<VisualState x:Name="FullScreenPortrait"/>
<Storyboard>
<ObjectAnimationUsingKeyFrames Storyboard.TargetName="backButton"
Storyboard.TargetProperty="Style">
<DiscreteObjectKeyFrame KeyTime="0:0:0" Value="{StaticResource
PortraitBackButtonStyle}"/>
</ObjectAnimationUsingKeyFrames>
</Storyboard>
</VisualState>
</VisualStateGroup>
<VisualState x:Name="Snapped">
<Storyboard>
</Storyboard>
</VisualState>
</VisualStateManager.VisualStateGroups>
```

Die beiden schon vordefinierten Änderungen für den Back-Button und den Seiten-Titel:

```
<ObjectAnimationUsingKeyFrames Storyboard.TargetName="backButton"
Storyboard.TargetProperty="Style">
<DiscreteObjectKeyFrame KeyTime="0:0:0" Value="{StaticResource
SnappedBackButtonStyle}"/>
</ObjectAnimationUsingKeyFrames>
<ObjectAnimationUsingKeyFrames Storyboard.TargetName="pageTitle"
Storyboard.TargetProperty="Style">
<DiscreteObjectKeyFrame KeyTime="0:0:0" Value="{StaticResource
SnappedPageHeaderTextStyle}"/>
</ObjectAnimationUsingKeyFrames>
```

Wir beeinflussen zusätzlich die Rendering des ScrollViewers:

```
<ObjectAnimationUsingKeyFrames Storyboard.TargetName="scrollViewer1"
Storyboard.TargetProperty="Margin">
<DiscreteObjectKeyFrame KeyTime="0:0:0">
<DiscreteObjectKeyFrame.Value>
<Thickness>40,20,40,20</Thickness>
</DiscreteObjectKeyFrame.Value>
</DiscreteObjectKeyFrame>
</ObjectAnimationUsingKeyFrames>
</Storyboard>
</VisualState>
</VisualStateGroup>
</VisualStateManager.VisualStateGroups>
```

...

## Test

Starten Sie die App und testen Sie die Reaktion der beiden Seiten auf Ansichtswechsel durch das Andocken der App (siehe folgende Abbildung).

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_501_0.png)

Die Variante mit dem VisualStateManager:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_501_1.png)

## Bemerkung

Natürlich sind noch weitere Szenarien denkbar, so könnten Sie beispielsweise mit zunehmender Bildschirmauflösung auch weitere Controls anzeigen lassen, die sonst über zusätzliche Menüs erreichbar sind.

## R161 Die Modern UI-Live Tiles ansteuern

Auf gestandene Desktop-Anwendungsprogrammierer wartet hier eine echte Neuerung: statt statischer Desktop-Symbole bieten Apps die Möglichkeit, zeitgesteuert zusätzliche Inhalte in der zugehörigen App-Kachel darzustellen. Dies können neben ganz normalen Text auch Grafiken sein. Nicht genug der Flexibilität, auch die Größe der Kacheln (quadratisch, rechteckig) auf dem Desktop ist steuerbar.

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_502_0.png)

Welche Kachelvorlagen noch möglich sind, zeigt die folgende Seite:

LINK: http://msdn.microsoft.com/de-de/library/windows/apps/hh761491.aspx

Doch diese Flexibilität hat auch ihre Tücken: Es wird sich kaum jemandem erschließen, warum zum Beispiel die Kachel für die Kontakte mit wechselnden Inhalten daherkommen muss. Vielleicht, um etwas mehr Leben auf den Desktop zu bringen, oder nur um ein paar bunte Bilder durch die Gegend zu "schubsen". Gleiches trifft auf die News zu, wo andauernd ein und dasselbe Bild mal größer und mal kleiner dargestellt wird.

> > **HINWEIS:** Hier hilft nur eins: Abschalten der Kachelaktualisierung, um nicht "des Wahnsinns fette Beute" zu werden.

Abgesehen von diesen Negativbeispielen aus dem Hause Microsoft gibt es sicher genug Anwendungen, wo es angebracht ist, den Nutzer auch auf dem Modern UI-Desktop darüber zu informieren, dass zum Beispiel eine neue E-Mail eingegangen ist, die Schwiegermutter zu Besuch kommt, etc.

In unserem Beispiel wollen wir Ihnen zeigen, wie Ihre App Inhalte (Text und Grafik) auf der Kachel ändert.

> > **HINWEIS:** Wir gehen nicht auf zeitgesteuerte Aktualisierungen von Webinhalten etc. ein, dies würde zu weit führen und umfangreichere Ausführungen erfordern, die nicht Gegenstand dieses Buches sind.

## Vorbereitung

Bevor es losgeht, müssen wir uns erst die NotificationsExtensions-Library "besorgen", andernfalls stehen Sie vor der anspruchsvollen Aufgabe, die LiveTiles für XML-Programmierung anzusteuern.

Laden Sie also zunächst das Microsoft-Beispiel aus dem Windows Dev Center herunter:
LINK: http://code.msdn.microsoft.com/windowsapps/app-tiles-and-badges-sample-5fc49148/file/51084/22/App%20tiles%20and%20badges%20sample.zip

Packen Sie die Datei App tiles and badges sample.zip aus und öffnen Sie das Projekt. Kompilieren Sie dieses und kopieren Sie aus dem /bin-Verzeichnis die dort ebenfalls abgelegte Datei NotificationsExtensions.winmd in Ihr eigenes App-Projekt. Erstellen Sie nun in Ihrem Projekt einen Verweis auf diese Datei.

Damit ist die Library erfolgreich in Ihr Projekt eingebunden und kann genutzt werden. Doch was bietet diese Library eigentlich? Die Bibliothek bietet Unterstützung für:

- BadgeContent (Anzeige von Ziffernsymbolen auf der Kachel)
- TileContent (Anzeige von Grafiken/Texten auf der Kachel)
- ToastContent (Anzeige von ToastNotifications am rechten oberen Bildschirmrand)

Unser Beispiel beschränkt sich auf den Namespace TileContent.

## Oberfläche

Erstellen Sie, wenn noch nicht vorhanden, Ihre Store App und fügen Sie entsprechend obiger Anleitung die Datei NotificationsExtensions.winmd und den Verweis darauf ein.

Erzeugen Sie weiterhin einen Unterordner Images, in den Sie drei PNG-Grafiken einfügen (möglichst quadratisch und nicht allzu groß). Zusätzlich benötigen Sie ein großes Logo (310x150 Pixel), das Sie in den Assets-Ordner des Projekts einfügen. In der Datei Package.appxmanifest müssen Sie dieses Logo der Kachel zuweisen (siehe folgende Abbildung).

Damit ist Ihre App nun auch in der Lage, breite Kacheln zu erzeugen und anzuzeigen, andernfalls erstellt WinRT für Ihre App immer nur eine quadratische Kachel.

Auf der Startseite der App erstellen Sie abschließend fünf Schaltflächen, über die wir zur Laufzeit die Kacheln ansteuern wollen.
