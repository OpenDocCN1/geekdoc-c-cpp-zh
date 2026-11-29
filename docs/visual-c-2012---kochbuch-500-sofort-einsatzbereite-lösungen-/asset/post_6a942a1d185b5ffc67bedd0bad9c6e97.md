
## Quelltext (BasicPage2.xaml.cs)

Wurde eine Seite per Frame angesteuert, können Sie über die Methode OnNavigatedTo auswerten, welche Parameter übergeben wurden und bzw. wie die Seite aufgerufen wurde:

```
protected override void OnNavigatedTo(NavigationEventArgs e)
{
}
```

Die Basis-Methode aufrufen, dies ist für die weitere Navigation wichtig:

```
base.OnNavigatedTo(e);
```

Wir klinken uns zusätzlich in das Navigating-Ereignis des Frames ein, auf diese Weise lässt sich z.B. das spätere Verlassen der Seite verhindern:

```
this.Frame.Navigating += Frame_Navigating;
TextBlock1.Text = "";
```

Wurde ein Parameter übergeben (diese Sicherheitsabfrage sollte Sie nicht vergessen), werten wir diesen aus:

```
if (e.Parameter != null)
{
    BasicPage1 page1 = (BasicPage1)e.Parameter;
    TextBlock1.Text = page1.TextBox1.Text;
}
```

Über die NavigationMode-Eigenschaft können Sie bestimmen, ob eine Seite erstmals angesteuert wurde (New), ob diese per Back oder Forward aufgerufen wurde:

```
TextBlock2.Text = e.NavigationMode.ToString();
```

Wird die Seite verlassen, steht Ihnen ebenfalls eine Methode zur Verfügung, in der Sie das Ziel und die Navigationsmethode ermitteln können:

```
protected override void OnNavigatedFrom(NavigationEventArgs e)
{
    base.OnNavigatedFrom(e);
    Debug.WriteLine("# OnNavigatedFrom : NavigationMode=" +
    e.NavigationMode.ToString());
    Debug.WriteLine("# OnNavigatedFrom : SourcePageType=" +
    e.SourcePageType.ToString());
}
```

Besser eignet sich jedoch das Frame.Navigating-Ereignis, hier können Sie beispielsweise eine Navigation abbrechen (Back-Button):

```
async void Frame_Navigating(object sender, NavigatingCancelEventArgs e)
{
}
```

Ist die CheckBox nicht aktiviert, kann der Nutzer die Seite nicht verlassen:

```
if (CheckBox1.IsChecked != true)
{
```

Wir zeigen zusätzlich noch eine Meldung an:

```
e.Cancel = true;
MessageDialog msgdlg = new MessageDialog(
    "Keine Erlaubnis zum Verlassen der Seite!", "Wichtige Meldung");
var res = await msgdlg.ShowAsync();
}
```

HINWEIS: Obiges Ereignis können Sie erst mit dem Laden der Seite zuweisen, im Konstruktor der Seite ist der Wert von Frame noch nicht zugewiesen (null)!

Falls möglich, navigieren wir zur Ausgangsseite zurück:

```
private void Button_Click_2(object sender, RoutedEventArgs e)
{
    if (this.Frame.CanGoBack)
        this.Frame.GoBack();
}
```

## Quelltext (App.xaml.cs)

Neben der direkten Navigationsüberwachung in den einzelnen Seiten können Sie auch eine zentrale Kontrolle realisieren, indem Sie die Ereignisse bereits in der App-Klasse "anzapfen":

```
protected override void OnLaunched(LaunchActivatedEventArgs args)
{
...
    rootFrame.Navigated += rootFrame_Navigated;
    rootFrame.Navigating += rootFrame_Navigating;
    Window.Current.Activate();
}
```

Zur Auswertung nutzen wir lediglich das Ausgabefenster, Sie könnten aber auch hier Navigationen in Abhängigkeit von bestimmten Seitenzuständen stoppen:

```
void rootFrame_Navigating(object sender, NavigatingCancelEventArgs e)
{
    Debug.WriteLine("RootFrame.Navigating NavigationMode=" +
        e.NavigationMode.ToString());
    Debug.WriteLine("RootFrame.Navigating SourcePageType=" +
        e.SourcePageType.ToString());
}
```

```
void rootFrame_Navigated(object sender, NavigationEventArgs e)
{
    Debug.WriteLine("RootFrame.Navigated NavigationMode=" +
        e.NavigationMode.ToString());
    Debug.WriteLine("RootFrame.Navigated SourcePageType=" +
        e.SourcePageType.ToString());
}
```

## Test

Damit können wir auch schon in die Testphase gehen. Starten Sie die App und geben Sie auf der ersten Seite (BasicPage1) etwas in die TextBox ein. Klicken Sie nachfolgend auf die Navigationsschaltflächen, um zur zweiten Seite (BasicPage2) zu navigieren.

Haben Sie die Parameterübergabe gewählt, sollte der Wert aus der ersten Seite auch angezeigt werden. Ein Versuch mittels Back-Button, auf die erste Seite zurückzuwechseln, wird durch das Frame.Navigating-Ereignis unterbunden. Erst wenn die CheckBox markiert wurde, kann die Seite auch verlassen werden.

Wechseln Sie zur ersten Seite, ändern Sie den Inhalt der TextBox und rufen Sie dann die GoForward-Methode über die entsprechende Schaltfläche auf. Sie landen wieder auf BasicPage2. Beachten Sie in diesem Fall jedoch einmal die Auswertung des übermittelten Parameters.

> HINWEIS: Sie werden feststellen, dass zwar die OnNavigatedTo-Methode erneut aufgerufen wird, allerdings ist der übergebene Parameter nicht mehr aktuell, d.h., es wird der Parameter vom letzten Aufruf angezeigt. Unterscheiden können Sie diesen Fall über die NavigationMode-Eigenschaft, diese hat jetzt den Wert Forward und nicht New.

Im Ausgabefenster von Visual Studio können Sie sich ganz nebenbei auch die Debug-Ausgaben unserer App ansehen, die wir über die Navigation-Ereignisse des Frame-Objekts ausgegeben haben:

```
## OnNavigatedFrom : SourcePageType=Navigation.BasicPage1
RootFrame.Navigating NavigationMode=Forward
RootFrame.Navigated SourcePageType=Navigation.BasicPage2
RootFrame.Navigated NavigationMode=Forward
RootFrame.Navigated SourcePageType=Navigation.BasicPage2
### OnNavigatedTo #######################
RootFrame.Navigating NavigationMode=Back
RootFrame.Navigated SourcePageType=Navigation.BasicPage1
RootFrame.Navigated NavigationMode=Back
RootFrame.Navigating NavigationMode=Back
RootFrame.Navigated SourcePageType=Navigation.BasicPage1
RootFrame.Navigated NavigationMode=Back
### OnNavigatedFrom : SourcePageType=Navigation.Back
# OnNavigatedFrom : SourcePageType=Navigation.BasicPage1
RootFrame.Navigating NavigationMode=Forward
RootFrame.Navigated SourcePageType=Navigation.BasicPage2
RootFrame.Navigated NavigationMode=Forward
RootFrame.Navigated SourcePageType=Navigation.BasicPage2
###############################
```

## Bemerkung

Wie Sie die Navigationshistorie beim App-Ende abspeichern können, zeigt Ihnen das Rezept

- R149 App-Zustände vor dem Programmende sichern

## R152 Informationen zwischen Seiten austauschen

Verfügt Ihre App über mehr als eine Seite, was meist der Fall sein wird, so stehen Sie zum einen vor der Aufgabe, einen Seitenwechsel zu realisieren, zum anderen müssen häufig auch Informationen an die aufgerufene Seite übergeben werden.

Wie Sie diese Aufgabe mit Hilfe der Methode OnNavigatedTo und deren Parameter e.Parameter realisieren können, zeigt Ihnen das Rezept

- R151 Zwischen App-Seiten navigieren

Alternativ können Sie natürlich jederzeit auch globale statische Variablen nutzen, was jedoch nicht sehr elegant und übersichtlich ist.

## R153 Auflösungsabhängige Bild-Ressourcen einbetten

Vermutlich ist Ihnen die technische Entwicklung der letzten Zeit nicht verborgen geblieben und so werden Sie sicher auch den Trend zu immer größeren Bildschirmauflösungen verfolgt haben. Dies betrifft im Wesentlichen die sogenannten Tablets. Spitzenreiter ist derzeit das Nexus 10 von Samsung mit einer Auflösung von 2560x1600 Pixeln auf einer Fläche von 10 Zoll. Dagegen nehmen sich die aktuellen Auflösungen der Surface-Tablets von Microsoft mit gerade mal 1366x768 Pixeln auf fast 11 Zoll recht bescheiden aus. Gehen Sie jedoch davon aus, dass auch hier die Entwicklung weitergeht.

Wichtig ist an dieser Stelle nur, dass es Ihre App mit einer recht großen Bandbreite an Bildschirmauflösungen aufnehmen muss. Schwachpunkt dabei ist meist die Auflösung von Pixelgrafiken, die je nach Bildschirmauflösung schon recht stark skaliert werden müssen, um den gleichen Platz auf dem Display zu füllen. Bezugen auf obiges Beispiel müsste eine Grafik doppelt so große Abmessungen haben, um in der gleichen Größe dargestellt zu werden

Für diesen Fall haben die Microsoft-Entwickler vorgesorgt. So können Sie Ihre App für fast jeden Einsatzfall entsprechende Pixelgrafiken mitgeben. WinRT kümmert sich zur Laufzeit darum, welche Grafik zu welcher Bildschirmauflösung am besten passt. Allerdings müssen Sie sich in diesem Fall an gewissen Konventionen halten, was die Benennung der Grafiken anbelangt. Speichern Sie einfach mehrere Versionen der Grafik mit unterschiedlicher Auflösung, die der folgenden Namenskonvention folgen:
