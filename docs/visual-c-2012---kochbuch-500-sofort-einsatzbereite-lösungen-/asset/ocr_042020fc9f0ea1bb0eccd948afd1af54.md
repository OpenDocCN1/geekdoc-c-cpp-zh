Mehr über die Start-Methode bzw. das zugehörige Process-Objekt finden Sie in den Rezepten

+   R239 Ein externes Programm starten

+   R240 Eine externe Anwendung starten und überwachen

# R212 Eine Dateiverknüpfung erzeugen

Unterstützt Ihr Programm einen bestimmten Dateityp (.DBX, XLS etc.) ist es sinnvoll, wenn Sie dem Anwender ein entsprechendes Kontextmenü zur Verfügung stellen:

![](bbox=[0.11, 0.32, 0.53, 0.65])

Unterstützen können Sie

+   Open (Öffnen)

+   Print (Drucken)

+   Print To

indem Sie die Registry um entsprechende Einträge erweitern. Die Variante Print To haben Sie sicherlich noch in keinem Kontextmenü gefunden, handelt es sich doch um die Aktion die ausgeführt wird, wenn ein Dokument mittels Drag & Drop auf ein Druckersymbol gezogen wird.

Folgende Einträge müssen Sie in der Registry vornehmen (Beispiel Metafiles):

```
01: HKEY_CLASSES_ROOT\.wmf = metafile
02: HKEY_CLASSES_ROOT\Metafile = Windows Metafile
03: HKEY_CLASSES_ROOT\Metafile\DefaultIcon = c:\Test\Test.exe,0
```