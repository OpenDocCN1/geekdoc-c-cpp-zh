# # R159 Einstellungen über mehrere Geräte synchronisieren

In Zeiten des Internets ist es sicher sinnvoll, gemeinsame App-Einstellungen auf den Geräten eines Nutzers zu synchronisieren (Account-Daten, Spieltstände ...). Wie dies prinzipiell funktioniert, zeigt das Rezept

+   - R158 Das Einstellungen-Panel verwenden

Beachten Sie jedoch auch die Anmerkungen am Ende des Beispiels, die auf den Unterschied zwischen Theorie und Praxis eingehen.

# # R160 Auf Größen- und Formatänderungen reagieren

Wer bisher reine Windows-Anwendungen entwickelt hat, kennt sicher in der einen oder anderen Form ein Windows.SizeChanged-Ereignis, mit dem man auf Größenänderungen des Formulars reagieren konnte. Prinzipiell stehen Sie bei den Apps vor derselben Aufgabe, nur dass es sich jetzt nicht um kontinuierliche Größenänderungen handelt.

So müssen Sie zum einen auf die Drehung des Gerätes achten (damit wechselt auch das Auflösungsverhältnis), zum anderen ist ab einer Bildschirmgröße von 1366x768 Pixeln auch ein Andocken der App möglich. In diesem Fall verfügt die angedockte App nur noch über eine Mindestbreite von 320 Pixeln (bei höheren Bildschirmauflösungen entsprechend mehr).

In diesem Rezept wollen wir Ihnen zeigen, wie Sie auf das Ändern der App-Ansicht per C#- oder per XAML-Code reagieren können. Zwei Varianten bieten sich an:

+   - SizeChanged auswerten

+   - VisualStateManager

Unsere App verfügt dazu über die zwei zusätzlichen Seiten BasicPage2 und BlankPage1, die auf den entsprechenden Templates basieren.

# # Oberfläche & Quellcode (BasicPage1)

Fügen Sie der Oberfläche zwei Schaltflächen für den Start der weiteren Seiten hinzu:

```
...
<ScrollViewer VerticalScrollBarVisibility="Auto" HorizontalScrollBarVisibility="Auto"
    Grid.Row="1" ZoomMode="Disabled">
    <StackPanel>
    <Button Grid.Column="1" Content="Reagieren per Code" Margin="8,0,8,50"
        Style="{StaticResource TextButtonStyle}" Click="Button_Click_2" />
    <Button Grid.Column="1" Content="Reagieren per VisualStateManager"
        Style="{StaticResource TextButtonStyle}" Click="Button_Click_3" />
    </StackPanel>
</ScrollViewer>
```