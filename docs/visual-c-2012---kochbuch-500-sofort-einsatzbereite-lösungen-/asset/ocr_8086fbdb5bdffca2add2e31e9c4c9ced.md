# Test

![](bbox=[0.11, 0.16, 0.54, 0.35])

# R42 Einen String mit Wiederholmuster erzeugen

LINQ ist auch hervorragend geeignet, um verschiedenste Arten von Strings zu erzeugen, so zum Beispiel auch Strings für Test- und Debugging-Zwecke.

Wollen Sie zum Beispiel einen String mit dem sich wiederholenden Muster "ABCABCABC..." der Länge N generieren, so gibt es elegante Lösungen:

```
string values = new string(
    Enumerable.Range(0, N)
    .Select(i => (char)('A' + i % 3))
    .ToArray());
```

Eine andere Lösung:

```
string values = string.Join(string.Empty,
    Enumerable.Repeat("ABC", N).
    ToArray());
```

# Oberfläche

Zum Testen öffnen Sie eine neue WPF-Anwendung und platzieren ein Label und zwei Buttons. Weisen Sie im XAML-Code dem Label eine Name-Eigenschaft (Label1) und zu erzeugen Sie durch Doppelklick auf jeden der zwei Buttons zwei Eventhandler:

```
...
<Grid Margin="5">
    <Grid.RowDefinitions>
        <RowDefinition Height="2*"/>
        <RowDefinition Height="3*"/>
    </Grid.RowDefinitions>
    <Label Name="Label1" Content="Label" HorizontalAlignment="Center"
```