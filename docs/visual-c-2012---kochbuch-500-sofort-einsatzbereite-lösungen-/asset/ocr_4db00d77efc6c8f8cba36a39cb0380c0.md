**HINWEIS:** Dateien können nicht nur an einem Speicherort ausgewählt werden, nach der Auswahl einer Datei kann der Nutzer auch in andere Verzeichnisse wechseln und dort Dateien selektieren. Stellen Sie sich also im Zweifel darauf ein, Dateien aus verschiedenen Quellen auswerten zu müssen.

Die grundsätzliche Vorgehensweise beim `FileSavePicker` ist die gleiche wie beim `OpenFilePicker`, nur dass Sie in diesem Fall per `FileTypeChoices` mögliche Dateiendungen vorgeben müssen. Die Standardauswahl für die Dateiendung bestimmen Sie mit `DefaultFileExtension`, einen möglichen Dateinamen können Sie per `SuggestedFileName` vorgeben. Die Anzeige des Dialogs erfolgt mit `PickSaveFileAsync`.

```
private async void Button_Click_3(object sender, RoutedEventArgs e)
{
Instanz erzeugen:
FileSavePicker filesave = new FileSavePicker();
Dateitypauswahl festlegen (diese filtern auch die Ansicht):
filesave.FileTypeChoices.Add("Vektorgrafik",
new List<string>() { ".wmf", ".emf" });
filesave.FileTypeChoices.Add("Pixelgrafik",
new List<string>() { ".jpg", ".png" });
Die Standard-Extension festlegen:
filesave.DefaultFileExtension = ".wmf";
Einen Dateinamen vorgeben (dieser kann editiert werden):
filesave.SuggestedFileName = "Karte.wmf";
Dialog anzeigen:
StorageFile file = await filesave.PickSaveFileAsync();
Rückgabeawait auswerten:
if (file != null)
{
ListBox1.Items.Add("Auswahl: " + file.Path);
await FileIO.AppendTextAsync(file, "Mal etwas Text schreiben ... \r\n");
}
}
```

WinRT bietet neben der Dateiauswahl auch eine Verzeichnisauswahl an, die Sie einsetzen können, um ein gültiges `StorageFolder`-Objekt eines beliebigen Verzeichnisses zu erhalten. Nachfolgend hat Ihre App vollen Zugriff auf dieses Verzeichnis.

**HINWEIS:** Voller Zugriff meint auch, dass Ihre App jetzt Dateien löschen kann, die eigentlich nicht im Zugriff Ihrer App stehen.