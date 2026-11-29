![](bbox=[0.11, 0.11, 0.48, 0.25])

HINWEIS: Den Schriftartnamen ermitteln Sie durch einfaches Doppelklick auf die Datei, im daraufhin angezeigten Font-Betrachter steht auch der Name des Fonts:

![](bbox=[0.11, 0.33, 0.83, 0.47])

Für die eigentliche Oberfläche des Testprogramms beschränken wir uns auf einen einfachen Text-Block:

```
<Window x:Class="Eigene_Schriftarten.Window1"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="Schriftarten einbetten" Height="117" Width="521">
<StackPanel>
<TextBlock FontFamily="myFonts/#Fraktur BT" FontSize="40">
Säure Gurken mit Zwiebeln
</TextBlock>
</StackPanel>
</Window>
```

In der Entwurfsansicht ab Visual Studio 2012 werden Sie den finalen Font bereits zu Gesicht bekommen, vorherige Versionen zeigten hier nur den Standard-Font an.

# Test

Die Laufzeitansicht:

![](bbox=[0.11, 0.84, 0.76, 0.93])