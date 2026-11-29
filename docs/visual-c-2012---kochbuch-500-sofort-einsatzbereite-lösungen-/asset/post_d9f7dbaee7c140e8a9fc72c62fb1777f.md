
## R109 Grafiken aus Ressourcen zur Laufzeit zuweisen

Im Gegensatz zu den Windows Forms ist das Laden von Grafiken per Code in WPF etwas mühevoller geworden, vor allem deshalb, weil wir auf den objektorientierten Ansatz mit "Properties.Resources..." verzichten müssen. Stattdessen legen wir in WPF die UriSource-Eigenschaft des Image-Controls fest.

Was sich auf den ersten Blick trivial anhört, dürfte für böses Erwachen sorgen, wenn Sie versuchen, dieser Eigenschaft einen String mit dem Namen der Ressource zuzuweisen.

Ein kleines Beispielprogramm zeigt, wie es richtig gemacht wird.

### Oberfläche

```xml
<Window x:Class="RessourceLaufzeit.Window1"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="Ressourcen zur Laufzeit laden" Height="300" Width="300" Loaded="Window_Loaded">
    <StackPanel>
        <Image Source="Images/Käfer.png" Stretch="None"/>
        <Image Name="Image2" Stretch="None"/>
        <Image Name="Image3" Stretch="None"/>
        <Image Name="Image4" Stretch="None"/>
    </StackPanel>
</Window>
```

Variante 1: Ressource zur Entwurfszeit festlegen:

Variante 2/3/4: Die Ressourcen legen wir erst zur Laufzeit fest:

Fügen Sie in Ihr Projekt noch ein Unterverzeichnis Images ein und kopieren Sie per Drag & Drop einige Grafikdateien hinein:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_341_0.png)

### Quelltext

Mit dem Laden des Formulars können Sie auch die Ressourcen zuweisen:

```csharp
...
```

```csharp
public partial class Window1 : Window
{
 ...
 private void Window_Loaded(object sender, RoutedEventArgs e)
 {
 ...
```

### Variante 1: Der ausführliche Weg über ein BitmapImage und eine Uri-Objekt

In diesem Fall muss das eigentliche Laden der Datei (egal ob extern oder intern) mit den Methoden BeginInit und EndInit eingeleitet bzw. beendet werden:

```csharp
BitmapImage bi = new BitmapImage();
bi.BeginInit();
bi.UriSource = new Uri("pack://application:,,,/Images/bookcase.png");
bi.EndInit();
Image2.Source = bi;
```

### Variante 2: Wir verwenden einen anderen Konstruktor für das Erstellen der BitmapImage-Instanz

In diesem Fall können wir auf die Verwendung von BeginInit und EndInit verzichten:

```csharp
Image1.Source = new BitmapImage(new Uri("images/browser.png", UriKind.Relative));
```

### Variante 3: Wir erzeugen ein BitmapFrame-Objekt:

```csharp
Image4.Source = BitmapFrame.Create(
    new Uri("pack://application:,,,/images/kuser.png"));
}
}
```

HINWEIS: In den Microsoft-Dokumentationen findet Sie beim BitmapImage noch die Eigenschaften DecodePixelWidth und DecodePixelHeight. Damit können Sie schon beim Laden des Bildes eine Skalierung durchführen (z.B. entsprechend der Anzeigefläche). Im Speicher wird jetzt nur ein Bild dieser Größe gehalten, eine dauernde Skalierung ist nicht mehr notwendig (weniger Speicher, weniger Rechenzeit).

### BEISPIEL: Verwendung DecodePixelWidth und DecodePixelHeight

```csharp
...
BitmapImage bi2 = new BitmapImage();
bi2.BeginInit();
bi2.DecodePixelWidth = 15;
bi2.DecodePixelHeight = 15;
bi2.UriSource = new Uri("pack://application:,,,/images/bookcase.png");
bi2.EndInit();
Image5.Source = bi2;
...
```

### Test

Nach dem Start sollten alle Grafiken angezeigt werden. Beachten Sie auch die unterste Grafik, diese wurde mit DecodePixel... verkleinert:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_342_0.png)

## R110 Sonderzeichen im Content darstellen

Möchten Sie für Beschriftung oder Inhalt Ihrer Controls auch Sonderzeichen einsetzen, werden Sie recht schnell von der Syntax-Prüfung "zurückgepfiffen":

```xml
`<StackPanel>`
`<Label>Hallo User, hier kommen Sonderzeichen: & </Label>`
```

Probleme werden Sie immer dann bekommen, wenn es sich bei dem Zeichen um eines der XML-Sonderzeichen handelt. Die Zeichen &, <, > und " werden wie folgt kodiert:

| Zeichen | Code |
|---|---|
| & | &amp; |
| ' | &apos; |
| < | &lt; |
| > | &gt; |
| " | &quot; |
| Leerzeichen | &#160; |

### BEISPIEL: Verwendung von & im Content eines Labels

```xml
`<Label>Hallo User, hier kommen Sonderzeichen: Doberman &amp; Gewürmus</Label>`
```

### Sonderfall Leerzeichen

Auf einen Sonderfall müssen wir unbedingt noch eingehen, da es sich hier um eine Besonderheit des XAML-Compilers handelt. Die Rede ist von der Ausgabe mehrfacher Leerzeichen und von Zeilenumbrüche, die per Default nicht berücksichtigt werden.

### BEISPIEL: Die folgenden Anweisungen erzeugen unterschiedliche Ausgaben, obwohl eigentlich derselbe Content zugewiesen wurde:

```xml
`<Label>Hallo User, hier kommen Leerzeichen: % Text</Label>`
`<Label Content="Hallo User, hier kommen Leerzeichen: % Text" />`
```

Die Ausgabe:

```
Hallo User, hier kommen Leerzeichen: % Text
Hallo User, hier kommen Leerzeichen: % Text
```

Mit dem Attribut `xml:space` können Sie das Verhalten des Compilers beeinflussen, sodass auch mehrfache Leerzeichen und Zeilenumbrüche richtig interpretiert werden.

HINWEIS: Doch Achtung: In diesem Fall werden auch die Formatierungen im XAML-Quelltext (Einrückungen!) berücksichtigt.

### BEISPIEL: Berücksichtigung von Leerzeichen und Zeilenumbrüchen

```xml
<Label xml:space="preserve">Hallo User,
hier steht jede Menge
Text mit Leerzeichen!
</Label>
```

Hallo User,
hier steht jede Menge
Text mit Leerzeichen!

Alternativ steht Ihnen auch die Variante mit der Kodierung als Sonderzeichen zur Verfügung:

```xml
<Label>Hallo User, hier kommen Leerzeichen: &#160;&#160;&#160;&#160;&#160;&#160;&#160;Text</Label>
```

Die Ausgabe:

Hallo User, hier kommen Leerzeichen: Text

## R111 Eigene Schriftarten in die Anwendung einbetten

WPF-Anwendungen sollen optisch was "hermachen" und so steht sicher auch die Frage, wie man eigene Schriftarten in der Anwendung nutzen kann.

Im Gegensatz zu den Windows Forms-Anwendungen ist es in WPF-Anwendungen recht trivial, eigene Schriftarten einzubetten und einzelnen Controls Styles zuzuweisen:

- Kopieren Sie die gewünschte Schriftart per Drag & Drop in Ihr WPF-Projekt.
- Weisen Sie einfach der FontFamily-Eigenschaft den Namen der Schriftart zu.

Doch Achtung, hier lauert ein hinterhältiger Fehler:

HINWEIS: Wie schon oben beschrieben, müssen Sie den Namen der Schriftart zuweisen, dies ist nicht der Dateiname!

### Oberfläche

Fügen Sie in Ihr WPF-Projekt einen Unterordner myFonts hinzu (das sorgt für etwas Ordnung im Projekt) und kopieren Sie in diesen die gewünschte Font-Datei:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_345_0.png)

HINWEIS: Den Schriftartnamen ermitteln Sie durch einfaches Doppelklick auf die Datei, im daraufhin angezeigten Font-Betrachter steht auch der Name des Fonts:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_345_1.png)

Für die eigentliche Oberfläche des Testprogramms beschränken wir uns auf einen einfachen Text-Block:

```xml
<Window x:Class="Eigene_Schriftarten.Window1"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="Schriftarten einbetten" Height="117" Width="521">
<StackPanel>
<TextBlock FontFamily="myFonts/#Fraktur BT" FontSize="40">
Säure Gurken mit Zwiebeln
</TextBlock>
</StackPanel>
</Window>
```

In der Entwurfsansicht ab Visual Studio 2012 werden Sie den finalen Font bereits zu Gesicht bekommen, vorherige Versionen zeigten hier nur den Standard-Font an.

### Test

Die Laufzeitansicht:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_345_2.png)

## R112 WPF-Controls trotz Layout frei positionieren

Manchmal steht man vor dem Problem, Controls innerhalb der Oberfläche gänzlich frei zu positionieren, obwohl alle anderen Controls in ein festes Layout (z.B. UniformGrid, Stackpanel etc.) eingebunden sind.

Hier hilft nur ein kleiner Trick weiter: Verwenden Sie ein Canvas-Element, dessen Höhe und Breite Sie bei null belassen. Dieses ist also selbst unsichtbar, ermöglicht aber allen enthaltenen Controls eine freie Positionierung über den Rand hinaus.

### Oberfläche (XAML)

```xml
<Window x:Class="FreiePositionieren.Window1"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="Window1" Height="300" Width="300">
    <Grid>
        <UniformGrid>
            <Button>Test 1</Button>
            <Button>Test 2</Button>
            <Button>Test 3</Button>
            <Button>Test 4</Button>
            <Button>Test 5</Button>
            <Button>Test 6</Button>
            <Button>Test 7</Button>
            <Button>Test 8</Button>
            <Button>Test 9</Button>
        </UniformGrid>
        <Canvas>
            <Button Canvas.Top="50" Canvas.Left="140" Width="100" Height="100" Background="Blue"
                Foreground="Yellow">Freie Positioniert</Button>
        </Canvas>
    </Grid>
</Window>
```

Zunächst die fest positionierten Elemente:

Und hier kommt unser Canvas, dessen enthaltene Elemente Sie frei positionieren können:

### Test

Die beiden folgenden Abbildungen zeigen das erzeugte Fenster bei unterschiedlichen Skalierungen:
