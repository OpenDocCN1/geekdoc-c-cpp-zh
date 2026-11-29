```
}
```

Das folgende Ereignis wird durch die Teilen-Funktion auf der Charmebar aktiviert:

```
async void DataRequested(DataTransferManager sender, DataRequestedEventArgs args) {
}
```

Auch wenn Ihre App das Ereignis DataRequested prinzipiell unterstützt, kann es möglich sein, dass Ihre App noch nicht zum Datentransfer bereit ist (Daten noch nicht geladen, anderweitig beschäftigt etc.). In diesem Fall sollten Sie eine entsprechende Meldung anzeigen:

```
if (CheckBox1.IsChecked == true)
{
 args.Request.FailWithDisplayText("Bitte gedulden Sie sich noch etwas ...");
 return;
}
```

Um das DataPackage müssen wir uns nicht selbst kümmern, es wird gleich per Parameter übergeben:

```
DataPackage datapackage = args.Request.Data;
```

Wir setzen einen kurzen Titel (wird im Flyout angezeigt):

```
datapackage.Properties.Title = "Beispiel-App";
```

Optional können Sie auch eine längere Beschreibung einblenden:

```
datapackage.Properties.Description = "Daten aus der Beispiel-App";
```

Teilen Sie Bilddaten, können Sie auch eine Thumbnail-Grafik zuweisen, diese kann die Ziel-App anzeigen, bis das eigentliche Bild zur Verfügung steht:

```
datapackage.Properties.Thumbnail = RandomAccessStreamReference.CreateFromUri(
 new Uri("ms-appx:///Bulbon.png"));
```

Einen Text teilen:

```
datapackage.SetText(TextBox1.Text);
```

Eine Bitmap kopieren wir gleich mit:

```
datapackage.SetBitmap(RandomAccessStreamReference.CreateFromUri(
 new Uri("ms-appx:///bulboff.png")));
```

Alternativ können Sie auch StorageFiles teilen:

```
datapackage.SetBitmap(RandomAccessStreamReference.CreateFromUri(
 new Uri("ms-appx:///bulboff.png")));
```

Package übergeben:

```
datapackage.SetStorageItems(items);
}
```

Nicht in jedem Fall ist es sinnvoll, auf die Kenntnisse des Nutzers zu vertrauen (Charmebar aufrufen, Funktion Teilen anklicken ...). Sie können die Teilen-Funktion auch direkt aus Ihrer App heraus aktivieren, rufen Sie dazu einfach die Methode ShowShareUI auf: