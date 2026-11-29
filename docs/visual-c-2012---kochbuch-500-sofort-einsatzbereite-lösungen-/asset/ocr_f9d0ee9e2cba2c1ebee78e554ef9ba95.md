```
}
```

Damit kommen wir zu einem der "Sorgenkinder", dem Kopieren von Bilddaten:

```
private void Button_Click_6(object sender, RoutedEventArgs e)
{
}
```

Da wir keinen direkten Zugriff auf das BitmapImage von Image1 haben, hatten wir bereits beim Laden der Seite eine RandomAccessStreamReference für die Bilddatei erzeugt. Die können wir jetzt nutzen, um die Bilddaten in die Zwischenablage zu kopieren:

```
DataPackage datapackage = new DataPackage();
datapackage.SetBitmap(irandomdatasrc);
Clipboard.SetContent(datapackage);
}
```

Das Einfügen von Bilddaten:

```
private async void Button_Click_5(object sender, RoutedEventArgs e)
{
    DataPackageView dpv = Clipboard.GetContent();
```

Handelt es sich um eine Bitmap, versuchen wir sie auszulesen:

```
if (dpv.Contains(StandardDataFormats.Bitmap))
{
    try
```

Die Daten einer RandomAccessStreamReference zuweisen:

```
imgdata = await dpv.GetBitmapAsync();
if (imgdata != null)
{
```

Ein BitmapImage erzeugen und mit den Daten aus der RandomAccessStreamReference füllen:

```
BitmapImage img = new BitmapImage();
img.SetSource(await imgdata.OpenReadAsync());
```

Jetzt können wir das Bild anzeigen:

```
Image1.Source = img;
}
catch (Exception ex)
{
}
}
```

Möchten Sie Dateien kopieren oder verschieben, können Sie dies bekanntermaßen auch per Zwischenablage tun. Prinzipiell werden in diesem Fall jedoch nicht die Inhalte der Dateien kopiert, sondern es werden lediglich die Dateinamen und die auszuführende Operation in der Zwischenablage hinterlegt. Das Zielprogramm übernimmt die Dateireferenzen und führt die Operationen entsprechend aus.