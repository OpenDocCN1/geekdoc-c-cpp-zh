
```csharp
for (int i = 0; i < 100; i++)
{
    await Task.Delay(100); // simuliert Laden aus der Quelle
    _BeispielCollection.Add(new BeispielKlasse {
        Dummy = DateTime.Now.ToLongTimeString() });
}
}
```

HINWEIS: Um die Rückgabe des Task müssen Sie sich als Programmierer nicht kümmern, hier kommt dann der Compiler ins Spiel, der die nötigen Rückgabewerte bereitstellt

Der Aufruf der obigen Methode ist absolut simpel:

```csharp
private async void Button_Click_5(object sender, RoutedEventArgs e)
{
    await DatenabrufenAsync();
}
```

HINWEIS: Sie könnten auch auf die Angabe von async und await verzichten, aber dann gibt der Compiler eine (überflüssige) Warnung aus.

Das Schöne an dieser Lösung ist der Verzicht auf umständliche Thread-Programmierung und damit das nötige Umschalten in den Vordergrund-Thread. Gleichzeitig ist im Quellcode sofort erkennbar (async), dass die Methode asynchron ausgeführt wird.

## Test

Auch hier werden Sie feststellen, dass die Oberfläche beweglich bleibt, und dass die Daten "tröpfchenweise" in die Liste geladen werden:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_377_0.png)

## R129 Einen Ribbon in meine Anwendung einbinden

Bereits mit Office 2007 wurde von Microsoft das weit verbreitete Menü- und Toolbar-Konzept komplett über den Haufen geworfen, seitdem übernimmt der Ribbon (bzw. auf Neudeutsch das Menüband¹) in den Microsoft Anwendungen diese Funktion.

Auch Ihre WPF-Anwendungen können von den Vorzügen des Ribbon profitieren, bietet doch Microsoft eine entsprechende Library.

Unser Rezept zeigt Ihnen einen kleinen Überblick zur Verwendungsweise, über die Hintergründe und Details können Sie sich zum Beispiel in unserem Grundlagenbuch [Visual C# 2012 – Grund- und Profiwissen] informieren.

### Download/Installation

Waren Sie in den bisherigen Versionen darauf angewiesen, sich die Ribbon-Library nachträglich herunterzuladen und zu installieren, ist diese seit Visual Studio 2012 bereits in der Standardinstallation enthalten.

Wer noch mit einer früheren Version von Visual Studio arbeitet, muss die Library nachinstallieren. Sie finden diese unter der folgenden Adresse:

LINK: http://www.microsoft.com/en-us/download/details.aspx?id=11877

Für das erfolgreiche Einbinden des Ribbons in Ihr WPF-Projekt müssen Sie diesem noch einen Verweis auf System.Windows.Controls.Ribbon hinzufügen:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_378_0.png)

Damit sind die Vorbereitungen abgeschlossen und wir können uns der Umsetzung zuwenden.

## Oberfläche

Bevor Sie jetzt sofort drauflos schreiben und Berge von XAML-Code produzieren, ein Hinweis:

**HINWEIS:** Verwenden Sie die standardmäßige Windows-Klasse, wird das Ergebnis Ihrer Bemühungen nicht ganz den Erwartungen entsprechen. Die Schnellzugriffsleiste wird nicht, wie erwartet, in der Titelzeile des Fensters eingeblendet, sondern darunter. Besser klappt es mit der `RibbonWindow`-Klasse, die diese Aufgabe übernimmt. `RibbonWindow` integriert die Schnellzugriffsleiste wie gewünscht in die Kopfzeile.

Ändern Sie also zunächst die bereits vorhandene Fenster-Definition wie folgt:

```xml
<RibbonWindow x:Class="Ribbon_Bsp.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="MainWindow" Height="250" Width="500" WindowStartupLocation="CenterScreen">
...
</RibbonWindow>
```

Damit alles auch funktioniert, müssen Sie noch die Quellcode-Datei bearbeiten, da wir jetzt eine andere Basis-Klasse verwenden:

```csharp
using System.Windows.Controls.Ribbon;
...
public partial class MainWindow : RibbonWindow
{
    ...
}
```

Nun steht Ihren ersten Gehversuchen nichts mehr im Wege. Positionieren Sie einfach ein Ribbon-Element am oberen Fensterrand. Sie können dazu ein DockPanel oder ein Grid nutzen. Wir haben uns für die zweite Variante entschieden:

```xml
<Window x:Class="Ribbon_Bsp.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="MainWindow" Height="350" Width="525">
```

Gliederung der Seite:

```xml
<Grid>
</Grid>
```

Der Ribbon bestimmt die Höhe der ersten Zeile im Grid:

```xml
<Grid.RowDefinitions>
    <RowDefinition Height="Auto"/>
    <RowDefinition Height="*"/>
</Grid.RowDefinitions>
```

Den Ribbon der ersten Zeile zuordnen:

```xml
<Ribbon Grid.Row="0">
</Ribbon>
</Grid>
</Window>
```

**HINWEIS:** Alle weiteren Experimente spielen sich jetzt innerhalb der obigen Ribbon-Tags ab.

...

`<Ribbon Grid.Row="0">`

Die Symbolleiste für den Schnellzugriff stellt dem Anwender jederzeit einige wichtige Funktionen im oberen Fensterbereich bereit. Fügen Sie in den Ribbon ein RibbonQuickAccessToolBar-Element ein, dieses enthält dann die RibbonButton- oder RibbonSplitButton-Elemente.

```xml
<Ribbon.QuickAccessToolBar>
    <RibbonQuickAccessToolBar>
        <RibbonButton SmallImageSource="Images/page_copy.png"/>
        <RibbonSplitButton SmallImageSource="Images/page_paste.png"/>
    </RibbonQuickAccessToolBar>
</Ribbon.QuickAccessToolBar>
```

Neben den meist standardmäßig angezeigten Registerkarten gibt es auch kontextabhängige (meist farblich markiert), die im Zusammenhang mit Auswahlvorgängen oder Selektionen des Nutzers zusätzlich eingeblendet werden. Auch diese können Sie selbst realisieren:

`<Ribbon.ContextualTabGroups>`

Hier definieren wir die Gruppen mit ihren Farben:

`<RibbonContextualTabGroup Header="Kontextgruppe 1" Visibility="Visible" Background="#FFFFFF90C0" />`

`</RibbonContextualTabGroup>
</Ribbon.ContextualTabGroups>`

Später können Sie mit dem ContextualTabGroupHeader-Attribut auf die obigen Gruppen Bezug nehmen.

Leider steht in der vorliegenden Form des Ribbons nicht die vom aktuellen Microsoft Office bekannte Backstage-Ansicht zur Verfügung. Sie müssen mit dem einfacheren Anwendungsmenü vorlieb nehmen. Dieses gliedert sich in eine Reihe von Schaltflächen auf der linken Seite, einen Detailbereich auf der rechten Seite und einen Fußzeilenbereich.

`<Ribbon.ApplicationMenu>`

Das Symbol für das Anwendungsmenü festlegen:

`<RibbonApplicationMenu SmallImageSource="Images/help.png">`

Der erste Haupteintrag:

`<RibbonApplicationMenuItem ImageSource="Images/CP45.ico" Header="Eintrag 1">`

Dieser Eintrag hat weitere Untereinträge:

```xml
<RibbonApplicationMenuItem Header="Untereintrag 1.1" />
<RibbonApplicationMenuItem Header="Untereintrag 1.2" />
<RibbonApplicationMenuItem Header="Untereintrag 1.3" />
<RibbonApplicationMenuItem Header="Untereintrag 1.4" />
<RibbonApplicationMenuItem Header="Untereintrag 1.5" />
</RibbonApplicationMenuItem>
```

Zweiter Haupteintrag:

```xml
<RibbonApplicationMenuItem ImageSource="Images/CP49.ico" Header="Eintrag 2"/>
```

Dritter Haupteintrag:

```xml
<RibbonApplicationMenuItem ImageSource="Images/CP49.ico" Header="Eintrag 3"/>
```

In den Detailbereich blenden wir eine Liste der zuletzt geöffneten Dateien ein:

```xml
<RibbonApplicationMenu.AuxiliaryPaneContent>
```

Ein Grid, um Überschrift und Liste zu trennen:

```xml
<Grid ScrollViewer.VerticalScrollBarVisibility="Auto">
```

Verzichten Sie nicht auf die automatische Anzeige der Scrollbars, ist die Liste länger, würden sonst Einträge abgeschnitten werden.

```xml
<Grid.RowDefinitions>
    <RowDefinition Height="Auto"/>
    <RowDefinition Height="*"/>
</Grid.RowDefinitions>
```

Die kleine Kopfzeile:

```xml
<Border Grid.Row="0" BorderBrush="DarkBlue" BorderThickness="0,0,0,1">
    <Label Content="Zuletzt geöffnete Dateien" />
</Border>
```

Die Liste befüllen wir zur Laufzeit:

```xml
<ListBox Grid.Row="1" Name="Dateiliste" />
</RibbonApplicationMenu.AuxiliaryPaneContent>
```

In der Fußzeile des Anwendungsmenüs blenden wir einen Copyright-Vermerk und eine Schaltfläche zum Beenden ein:

```xml
<RibbonApplicationMenu.FooterPaneContent>
    <Grid Margin="2">
        <Grid.ColumnDefinitions>
            <ColumnDefinition Width="*"/>
```
