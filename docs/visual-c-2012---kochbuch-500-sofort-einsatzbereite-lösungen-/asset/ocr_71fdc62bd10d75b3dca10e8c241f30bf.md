# R183 Audiodaten aufnehmen und wiedergeben

Wer sich an dieser Stelle mit Grauen an die Vorgehensweise unter Windows Forms etc. erinnert, sei beruhigt, WinRT bringt bereits alle nötigen Klassen mit, um "relativ" problemlos Audio-Daten in den verschiedensten Formaten aufzunehmen und wiederzugeben.

Unser Programm ermöglicht die Aufnahme von MP3-Dateien in die Musik-Bibliothek des Nutzers und deren Wiedergabe.

# Oberfläche

Erweitern Sie die Startseite der App um eine ListBox zur Anzeige der bereits aufgenommenen Dateien sowie um zwei Schaltflächen zum Starten und Stoppen der Aufnahme:

```
```
...
<StackPanel Margin="120,50,50,0" Name="MainStack" VerticalAlignment="Top">
    <StackPanel Orientation="Horizontal">
        <Button Click="Button_Click_2" Width="100">Record/Button>
        <Button Click="Button_Click_3" Width="100">Stop/Button>
        <TextBlock Name="TextBlock1" FontSize="24" FontWeight="Bold"
            Margin="50,0,0,0" VerticalAlignment="Center"/>
        Visibility="Collapsed">^ACHTUNG: Aufnahme</TextBlock>
    </StackPanel>
    <ListBox Name="ListBox1" Height="300" DoubleTapped="ListBox1_DoubleTapped"/>
    <MediaElement Name="MediaElement1" />
</StackPanel>
...
```
```

Der TextBlock dient lediglich der Anzeige einer gerade laufenden Aufnahme. Mit dem MediaElement können wir die Daten nach der Aufnahme wiedergeben.

Ihre App muss über folgende Funktionen verfügen, die Sie bitte in der Datei Package.appxmanifest freischalten:

# Funktionen

![](bbox=[0.112, 0.702, 0.375, 0.932])