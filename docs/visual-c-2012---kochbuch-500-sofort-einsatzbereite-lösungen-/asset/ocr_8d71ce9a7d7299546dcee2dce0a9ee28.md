Der Scandialog unterscheidet sich in diesem Fall etwas vom "ShowAcquireImage"-Dialog:

![](bbox=[0.112, 0.153, 0.88, 0.573])

Mehr dazu im Rezept

+   R193 Auf den Scanner zugreifen

# Grafikbearbeitung mit WIA

Neben dem reinen Import bietet sich WIA auch für die Bearbeitung von Bildern an. Nachdem diese in einem ImageFile-Objekt vorliegen, können diese mit dem ImageProcess-Objekt verarbeitet werden. Dazu erstellen Sie zunächst eine Instanz des ImageProcess-Objekts und weisen per Filter.s.Add-Methode spezielle Verarbeitungsfilter zu. Anschließend können Sie diese noch konfigurieren.

# BEISPIEL: Konvertieren einer eingescannten Grafik (ins TIFF-Format)

```
WTA.CommonDialog1 dlg = new WTA.CommonDialog1();
WTA.ImageFile img = new ImageFile();
WTA.ImageProcess proc;
if (openFileDialog1.ShowDialog() == System.Windows.Forms.DialogResult.OK)
{
```