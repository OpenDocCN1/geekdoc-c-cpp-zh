# Die Videoaufnahme starten:

```
private async void btnStartVideo_Click(object sender, RoutedEventArgs e)
{
    try
    {
```

# Auch hier zunächst die Auswahl der Kamera:

```
int camId = 0;
if (ComboBox1.Items.Count > 1) // mehr als eine Cam da
    camId = ComboBox1.SelectedIndex;
```

# Die gewünschte Ausgabedatei (Sie können auch in die Video-Bibliothek schreiben):

```
StorageFile file = await
    ApplicationData.Current.TemporaryFolder.CreateFileAsync("Bild.jpg",
    CreationCollisionOption.GenerateUniqueName);
```

# MediaCapture erzeugen:

```
mc = new MediaCapture();
```

# Geräteauswahl und -initialisierung:

```
MediaCaptureInitializationSettings mcsettings = new
    MediaCaptureInitializationSettings();
DeviceInformationCollection devinfo = await
    DeviceInformation.FindAllAsync(DeviceClass.VideoCapture);
mcsettings.VideoDeviceId = devinfo[camId].Id;
await mc.InitializeAsync(mcsettings);
```

# Das ist neu:

```
CaptureElement1.Source = mc;
await mc.StartPreviewAsync();
```

Wir weisen das MediaCapture-Objekt als Quelle für das CaptureElement zu und starten die Vorschau. Ab jetzt ist ein Live-Bild in der App zu sehen.

# Videoformat und -qualität festlegen:

```
MediaEncodingProfile recordProfile =
    MediaEncodingProfile.CreateMp4(VideoEncodingQuality.Auto);
```

# Pfad zur Datei zwischenspeichern:

```
videofilename = file.Path;
```

# Aufnahme starten:

```
await mc.StartRecordToStorageFileAsync(recordProfile, file);
}
catch (Exception ex)
{
}
}
```