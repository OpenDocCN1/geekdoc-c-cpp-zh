# Bemerkung

Sinnvoll nutzen können Sie diese Variante, um die Desktop-Kacheln zu animieren, zum Beispiel um Spiel- oder andere App-Zustände darzustellen. Bildverarbeitungsprogramme können das letzte bearbeitete Bild anzeigen etc.

# R162 Eine Dateiverknüpfung erstellen

Die Grundfunktionalität einer Dateiverknüpfung dürfte Ihnen sicher bekannt sein: Der Anwender klickt auf eine Datei, und es öffnet sich die entsprechende Anwendung zur Bearbeitung. Gleiches wollen wir auch in einer App realisieren. Dazu erstellen wir eine _Dateitypverknüpfung_ zum fiktiven Datentyp _book_ (einfach eine umbenannte Textdatei). Aus WinRT-Entwicklersicht handelt es sich um eine _File Type Association_-Extension, die wir entsprechend definieren/implementieren müssen.

# Oberfläche

Erstellen Sie lediglich eine Seite mit einer _ListBox_:

```
<ScrollViewer VerticalScrollBarVisibility="Auto" HorizontalScrollBarVisibility="Auto" Grid.Row="1" ZoomMode="Disabled" Margin="120,50,50,50"> <ListBox Name="ListBox1"/> </ScrollViewer>
```

Zusätzlich müssen Sie der Manifestdatei _Package.appxmanifest_ noch eine _Dateitypzuordnung_ hinzufügen, nur so erlangen Sie Zugriff auf die Datei, und es wird eine Verknüpfung zwischen App und Datei hergestellt:

![](bbox=[0.11, 0.605, 0.86, 0.935])