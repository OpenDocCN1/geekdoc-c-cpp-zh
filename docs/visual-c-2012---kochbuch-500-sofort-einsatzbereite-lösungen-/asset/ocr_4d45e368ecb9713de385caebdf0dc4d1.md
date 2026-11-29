HINWEIS: Die Verwendung der Image.FramFile-Methode wäre zwar mit weniger Schreibaufwand verbunden, allerdings haben Sie nachfolgend keinen Zugriff auf die Datei und somit können Sie diese temporäre Datei auch nicht löschen.

Alternativ hier der Weg über einen MemoryStream:

```
WIA.CommonDialog dlg = new WIA.CommonDialog();
WIA.ImageFile img;
img = dlg.ShowAcquireImage();
```

Hier ermitteln wir die Bilddaten,

```
WIA.Vector v = img.FileData;
```

kopieren diese in ein Byte-Array

```
byte[] bytes = (byte[])v.get_BinaryData();
```

und wandeln dieses in einen MemoryStream um:

```
MemoryStream ms = new MemoryStream(bytes);
```

Letzter Schritt ist die Anzeige des Bildes:

```
pictureBox1.Image = Image.FromStream(ms);
```

Haben Sie statt einer Digitalkamera einen Scanner angeschlossen, erscheint der bekannte Scan-Dialog von Windows.

![](bbox=[0.113, 0.553, 0.736, 0.863])