```
foreach (string s in listBox1.Items)
 zip.AddFiles("", ""^");

Speichern der ZIP-Datei:
 zip.Save(AppDomain.CurrentDomain.BaseDirectory + "Backup.zip");

Anzeige des Folders:
 Process.Start(AppDomain.CurrentDomain.BaseDirectory);

...

Ups, das war es schon, weniger Code ist wohl kaum möglich.
```

# Test

Nach dem Start genügt ein kurzer Klick auf die Schaltfläche und Sie erhalten die gewünschte ZIP-Datei:

| Datei | Größe | Typ |
| :--- | :--- | :--- |
| Backup.zip | 553 KB | ZIP-Komprimierter Ordner |
| Ionic.Zip.dll | 435 KB | Anwendungsverlängerung |
| ZIP_Bsp.exe | 10 KB | Anwendung |
| ZIP_Bsp.pdb | 30 KB | Program Debug Database |
| ZIP_Bsp.vshost.exe | 12 KB | Anwendung |
| ZIP_Bsp.vshost.exe.manifest | 1 KB | MANIFEST-Datei |

# R369 PDFs erstellen/exportieren

Viele Weg führen nach Rom ... und so finden sich in C# auch reichlich Möglichkeiten, Programmausgaben im bekannten PDF-Format zu Papier zu bringen:

+   - Crystal Report (Exportfunktion)
+   - Report Services (Exportfunktion)
+   - diverse Freeware und Shareware-Libraries

Auf die ersten beiden Varianten wollen wir im Rahmen dieses Abschnitts nicht eingehen, nur soviel: Arbeiten Sie mit Datenbankausgaben und einem der beiden o.g. Tools, nutzen Sie am besten deren PDF-Exportfunktionen.

> HINWEIS: Wesentlich umfangreichere Informationen zu den beiden o.g. Reportgeneratoren finden Sie in unserem Buch [Datenbankprogrammierung mit Visual C# 2012].