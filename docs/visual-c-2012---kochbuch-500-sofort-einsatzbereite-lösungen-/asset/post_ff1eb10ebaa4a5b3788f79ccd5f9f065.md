
Damit wir vom Caching auch etwas mitbekommen, hängen wir zusätzlich die Uhrzeit an den Rückgabestring an:

```
return "Hallo Welt, es ist " + DateTime.Now.ToString();
}
```

Ein Test mit Hilfe der Webdienst-Testseite führt allerdings nicht zum gewünschten Ergebnis, es wird immer die aktuelle Uhrzeit ausgegeben. Ein Blick in die Hilfe bringt die Erklärung:

Die HTTP-Methode der Testseite wurde in ASP.NET 2.0 von GET zu POST geändert. POSTs werden normalerweise jedoch nicht zwischengespeichert. Wenn Sie für die Testseite in einer ASP.NET 2.0-Webdienstanwendung die Verwendung von GET festlegen, funktioniert die Zwischenspeicherung ordnungsgemäß.

### Test

Erzeugen wir also einen kleinen Test-Client, der keine andere Aufgabe hat, als im Sekunden-Intervall das obige Funktionsergebnis in einer ListBox auszugeben:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1388_0.png)

HINWEIS: Nach dem Aufruf warten Sie einige Sekunden und schauen Sie sich dann die Werte in der ListBox an.

### Bemerkung

Natürlich hat diese Form des Caching auch ihre Grenzen:

- Werden geänderte Parameter übergeben, muss auch die Methode erneut ausgeführt werden.
- Das Caching beschränkt sich auf diesen Methodenaufruf, Sie können Daten nicht zwischen verschiedenen Webmethoden austauschen.
- Sie haben außer der zeitlichen Beschränkung keinen Einfluss auf das Caching.

Deshalb sollten Sie für komplexere Aufgaben besser die im Folgenden vorgestellte Lösung verwenden.

### Verwendung des Cache-API

Ähnlich wie bei den Session- bzw. Application-Variablen von Webanwendungen können Sie mit Hilfe des Cache-Objekts beliebige Daten in Ihrem Webservice zwischenspeichern. Dies kann ein DataSet, aber auch nur eine einfache String-Variable sein.

> HINWEIS: Beachten Sie, dass umfangreiche Datenmengen im Arbeitsspeicher des Servers gehalten werden. Dieser sollte also auch entsprechend ausgerüstet sein.

Zugriff auf das Objekt erhalten Sie per HttpContext.Current.Cache, mit Insert können Sie neue Einträge hinzufügen.

### BEISPIEL: Der erste Zugriff auf den Webservice soll als Uhrzeit abrufbar sein.

```
[WebMethod]
public string FirstAccess()
{
    string uhrzeit = HttpContext.Current.Cache["STARTZEIT"] as string;
}
```

Ist das Objekt noch nicht vorhanden:

```
if (uhrzeit == null)
```

Neuen Eintrag erzeugen:

```
HttpContext.Current.Cache.Insert("STARTZEIT", DateTime.Now.ToString(), null,
DateTime.Now.AddSeconds(120), TimeSpan.Zero);
uhrzeit = HttpContext.Current.Cache["STARTZEIT"] as string;
}
return "Hallo Welt, es ist " + uhrzeit;
}
```

Übergaben Sie an die Methode den Bezeichner, das zu speichernde Objekt, ein Abhängigkeitsobjekt, die Endzeit oder die Zeitdauer:

- Mit Hilfe des Abhängigkeitsobjekts können Sie auf Änderungen an diesem Objekt (z.B. ein DataSet) reagieren, der Cache-Eintrag verfällt.
- Geben Sie eine Zeitspanne an, müssen Sie die Endzeit mit DateTime.MaxValue festlegen.

## R484 Den Microsoft IIS nachträglich installieren

Nach der Installation von Visual Studio 2012 möchten Sie Ihre ASP.NET-Projekte sicher auch einmal auf ihrem lokalen IIS laufen lassen. Doch irgendwas funktioniert nicht richtig, Visual Studio verweigert die Zusammenarbeit und irgendwann kommt die Erkenntnis, dass der IIS (Internet Information Server) noch gar nicht installiert ist.

> HINWEIS: Unter Windows Vista/Windows 7/Windows 8 wird der IIS standardmäßig nicht installiert!

### Nachinstallieren IIS 7 bzw. 7.5 (Windows 7)

Wählen Sie in der Systemsteuerung (Programme und Features) auf der linken Seite Windows Funktionen ein- oder ausschalten und aktivieren Sie die WWW-Dienste sowie die unten gezeigten Verwaltungsdienste:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1390_0.png)

> HINWEIS: Achten Sie auch auf die Aktivierung der Option "Kompatibilität mit IIS-Metabasis und IIS 6-Konfiguration".

### ASP.NET registrieren

Nach erfolgreicher Installation müssen Sie noch ASP.NET registrieren. Wechseln Sie dazu in die Windows-Kommandozeile (Start|Alle Programme|Zubehör|Eingabeaufforderung) und geben Sie folgende Anweisung für das Framework 2.x ein:

```
C:\WINDOWS\Microsoft.NET\Framework\v2.0.50727\aspnet_regiis.exe -i
```

bzw. für .NET 4:

```
C:\WINDOWS\Microsoft.NET\Framework\v4.0.11208\aspnet_regiis.exe -i
```

Abschließend können Sie in Visual Studio auch auf dem lokalen IIS neue Projekte anlegen bzw. vorhandene Webprojekte auf den IIS portieren.

### Nachinstallieren IIS8 (Windows 8)

Auch hier öffnen Sie zunächst, wie im vorhergehenden Abschnitt, die Systemsteuerung (Programme und Features) und klicken auf den Link Windows Funktionen ein- oder ausschalten, um die WWW-Dienste sowie die unten gezeigten Verwaltungsdienste zu aktivieren.

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1391_0.png)

Achten Sie in diesem Zusammenhang auf den ASP.NET 4.5-Eintrag, der in obiger Abbildung hervorgehoben ist. Dieser installiert die ASP.NET-Unterstützung für den IIS, der spätere Aufruf von aspnet_regiis.exe ist nicht mehr nötig.

## R485 Die AJAX-Controls verwenden

Sicherlich haben auch Sie schon die mit Visual Studio gelieferten AJAX-Controls im Werkzeugkasten entdeckt:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1392_0.png)

Doch wofür lassen sich diese Controls einsetzen und welche Vorteile haben Sie bzw. Ihre Anwendung davon?

Diese Fragen soll das folgende Rezept beantworten, in welchem wir zwei umfangreichere Tabellen aus einer Datenbank auslesen und darstellen wollen. Tabelle 2 soll die Möglichkeit bieten, die Spalten einzeln zu sortieren, was in den bisherigen Implementierungen immer dazu geführt hat, dass die gesamte Seite neu aufgebaut wurde.

Hier hilft uns AJAX weiter. Mit dem ScriptManager wird die Grundlage für die Verwendung der anderen AJAX-Controls gelegt.

> HINWEIS: Beachten Sie, dass dieses Control vor allen anderen AJAX-Controls in die ASPX-Datei eingefügt wird.

Das UpdatePanel ermöglicht in Zusammenarbeit mit dem ScriptManager das partielle Rendering von Webseiten, d.h., Sie können Seitenbereiche erstellen, die sich unabhängig vom Rest der Seite aktualisieren lassen (in unserem Fall die zweite Tabelle).

Last but not least sollte der Nutzer bei länger dauernden Aktionen auch darüber informiert werden, dass noch etwas läuft und die Anwendung nicht etwa "hängt". Dafür bietet sich das UpdateProgress-Control an, das auf dem Client immer dann eingeblendet wird, wenn ein UpdatePanel aktualisiert wird. Die Verzögerung für die Anzeige dieses Bereichs können Sie mit der DisplayAfter-Eigenschaft festlegen, um das Ausblenden brauchen Sie sich nicht zu kümmern, das erfolgt automatisch.

In das UpdateProgress-Control selbst können Sie Hinweistexte oder auch Grafiken (animierte Gifs) einfügen, die dann während der Aktualisierung zu sehen sind.

### Oberfläche

Entwerfen Sie eine Anwendung nach folgendem Vorbild:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1393_0.png)

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1393_1.png)

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1393_2.png)

- In das Formular fügen Sie zunächst einen ScriptManager ein.
- Nachfolgend kopieren Sie ein Panel-Control in die Seite und fügen in dieses das erste GridView-Control ein. Legen Sie die ScrollBars-Eigenschaft des Panels mit Vertical fest, so können wir alle Datensätze in ersten Grid anzeigen, verbrauchen aber nicht zu viel Platz, da sich die Anzeigehöhe auf die Höhe des Panels beschränkt.
- Weiterhin benötigen wir ein UpdateProgress-Control, in das Sie eine animierte Gif-Grafik und einen Hinweistext (siehe Abbildung) einfügen. Dieser Bereich wird nur während der Aktualisierungsphase angezeigt, andernfalls ist er unsichtbar.
- Kommen wir jetzt zum Hauptgegenstand unseres Beispiel, dem UpdatePanel. Das ist der Bereich, auf den sich die Aktualisierung beschränken soll. Fügen Sie in das UpdatePanel ein GridView ein und legen Sie dessen AllowSorting-Eigenschaft auf True fest.
- Last but not least fügen Sie noch eine AccessDataSource in die Seite ein und konfigurieren diese auf die Tabelle Artikel. Binden Sie abschließend die beiden GridView-Controls an die DataSource.
