# # R166 FilePicker für die Dateiauswahl verwenden

Für die Auswahl von Dateien sind Sie auf entsprechende Dialoge angewiesen, mit denen der Nutzer zwischen Verzeichnissen navigieren kann, um letztlich einen oder mehrere Dateinamen auszuwählen. WinRT stellt Ihnen dazu folgende Dialoge zur Verfügung:

+   - FileOpenPicker
+   - FileSavePicker
+   - FolderPicker

Wir zeigen, wie Sie diese richtig verwenden.

# ## Oberfläche

Lediglich eine einfache App mit drei Schaltflächen und einer ListBox, um die Dialoge anzuzeigen bzw. deren Ergebnis auszuwerten:

```
...
<ScrollViewer VerticalScrollBarVisibility="Auto" HorizontalScrollBarVisibility="Auto"
    Grid.Row="1" ZoomMode="Disabled">
    <StackPanel Margin="120,50,80,0" Name="MainStack" Orientation="Horizontal">
    <StackPanel Margin="0,0,50,0">
    <Button Click="Button_Click_1">FileOpenPicker</Button>
    <Button Click="Button_Click_3">FileSavePicker</Button>
    <Button Click="Button_Click_4">FolderPicker</Button>
    </StackPanel>
    <ListBox Name="ListBox1" />
    </StackPanel>
</ScrollViewer>
...
```

# ## Quelltext

```
using Windows.Storage.Pickers;
...
```

Zum Öffnen von vorhandenen Dateien nutzen Sie, wie wohl schon vermutet, den FileOpenPicker. Fügen Sie dem Picker vor dem Aufruf eine Liste von zulässigen Datei-Extensions (z.B. ".png") hinzu und rufen Sie nachfolgend die Methode PickSingleFileAsync oder PickMultipleFilesAsync auf.

Leider ist eine Auswahl mit Platzhalter (z.B. ".icon*.png") nicht möglich, möchten Sie alle Dateien zur Auswahl anbieten, geben Sie als Filter ".*" an. Wichtig: Sie müssen wenigstens einen Filter definieren.

```
private async void Button_Click_2(object sender, RoutedEventArgs e)
{

```