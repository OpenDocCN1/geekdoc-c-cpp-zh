# Oberfläche

Erzeugen Sie eine App mit mindestens zwei Seiten und fügen Sie eine rudimentäre Navigation zwischen den Seiten hinzu:

```
...
<ScrollViewer VerticalScrollBarVisibility="Auto" HorizontalScrollBarVisibility="Auto"
	Grid.Row="1" ZoomMode="Disabled">
	<StackPanel Margin="120,50,0,0" Name="MainStack">
	<Button Click="Button_Click_2"Geh zur Seite 2</Button>
	</StackPanel>
</ScrollViewer>
...
```

HINWEIS: Durch die Verwendung zweier Seiten sehen Sie recht schön, dass die Tastaturauswertung seitenneutral erfolgt.

# Quelltext (BasicPage1.xaml.cs)

Wir navigieren zur zweiten Seite:

```
private void Button_Click_2(object sender, RoutedEventArgs e)
{
	this.Frame.Navigate(typeof(BasicPage2));
}
```

# Quelltext (App.xaml.cs)

Einbinden des Namespace für die Anzeige eines MessageDialog:

```
using Windows.UI.Popups;
...
	sealed partial class App : Application
	{
	...
	protected override void OnLaunched(LaunchActivatedEventArgs args)
	{
	...
		Window.Current.Activate();
		...
	}
	}
```

Mit der Anzeige der App installieren wir auch den Tastatur-Handler:

```
Window.Current.CoreWindow.KeyUp += CoreWindow_KeyUp;
	}
```

Wie Sie sehen, wird dieser vom zentralen App-Window bereitgestellt, unabhängig davon, welche Seite im zentralen Frame angezeigt wird.

```
async void CoreWindow_KeyUp(Windows.UI.Core.CoreWindow sender,
	Windows.UI.Core.KeyEventArgs args)
```