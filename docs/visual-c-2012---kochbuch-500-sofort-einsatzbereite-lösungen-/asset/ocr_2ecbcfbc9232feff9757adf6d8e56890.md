Das Ergebnis für obigen Aufruf:

![](bbox=[0.118, 0.159, 0.565, 0.472])

Allerdings unterliegen Sie hier Größenbeschränkungen (640x640), wenn Sie nicht _Google Maps for Business_ nutzen, eine Skalierung bzw. ein Verschieben des Kartenausschnitts, wie in unserem Beispielprogramm, ist dann nicht möglich.

Mehr dazu unter:

LINK: https://developers.google.com/maps/documentation/staticmaps/#URL_Parameters

# # R172 Eine Pause realisieren

Das ist eine Aufgabe, vor der Sie sicher schon viele Male gestanden haben: Dem Nutzer soll kurzzeitig etwas angezeigt werden oder eine Aktion soll verzögert ablaufen. Früher gab es dafür einen Pause-Befehl, aber das ist ja lange lange her und so müssen Sie sich nach einer anderen Lösung umschauen.

Gerade WinRT macht Ihnen hier das Leben nicht leicht, die Oberfläche soll ja nach wie vor bedienbar bleiben (fast and fluid ...). Doch auch hier bietet sich mit _Task.Delay_ ein Weg an.

# ## Oberfläche

Erstellen Sie eine App und fügen Sie der Startseite einen _Button_ und einen _ProgressRing_ hinzu:

```
```
<StackPanel Margin="120,50,50,0" Name="MainStack">
```
```