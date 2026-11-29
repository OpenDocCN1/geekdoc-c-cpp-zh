# Oberfläche

Erweitern Sie die Startseite der Store-App um eine TextBox, eine Schaltfläche und eine CheckBox:

```
...
<ScrollViewer VerticalScrollBarVisibility="Auto" HorizontalScrollBarVisibility="Auto"
Grid.Row="1" ZoomMode="Disabled" Margin="120,50,80,50">
<StackPanel>
<TextBlock Style="{StaticResource BasicTextStyle}">
Beispieltext zum Teilen:</TextBlock>
<TextBox Name="TextBox" AcceptsReturn="True" Height="300"/>
<StackPanel Orientation="Horizontal">
<Button Click="Button_Click"/>Teilen anzeigen/Button>
<CheckBox Name="CheckBox" IsChecked="True" Margin="10">
Teilen aktiviert</CheckBox>
</StackPanel>
</StackPanel>
</ScrollViewer>
...
```

# Quelltext

Zunächst binden wir die Namespaces ein:

```
...
using Windows.ApplicationModel.Contacts;
using Windows.ApplicationModel.Contacts.Provider;
...
public sealed partial class BasicPage1 : Datenaustausch.Common.LayoutAwarePage
{

```

Wir benötigen eine DataTransferManager-Instanz

```
DataTransferManager dtm;
```

die wir mit dem Öffnen der Seite initialisieren. Damit ist unsere App auch schon für die Datenfreigabe registriert:

```
protected override void OnNavigatedTo(NavigationEventArgs e)
{
dtm = DataTransferManager.GetForCurrentView();
}
```

Der DataTransferManager stellt uns das Ereignis DataRequested zur Verfügung, quasi ein Callback, wenn die entsprechende Funktionalität von WinRT angefordert wird:

```
dtm.DataRequested += DataRequested;
}
```

Mit dem Schließen der Seite sollten wir uns auch ordnungsgemäß "abmelden":

```
protected override void OnNavigatedFrom(NavigationEventArgs e)
{
dtm.DataRequested -= DataRequested;
}
```