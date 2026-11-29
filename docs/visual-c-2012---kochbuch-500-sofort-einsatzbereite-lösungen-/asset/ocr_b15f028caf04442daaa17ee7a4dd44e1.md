Diese TextBox zeigt uns die Standardausgabe an:

```
```xml
<TextBox Height="23" HorizontalAlignment="Left" Margin="12,55,0,0" Name="textBox1"
    VerticalAlignment="Top" Width="249" Text="{Binding ElementName=calendar1,
    Path=SelectedDate, Mode=OneWay}" />
```
```

In diesem Fall nutzen wir die Möglichkeit, die Spracheinstellung per Language-Eigenschaft vorzugeben:

```
```xml
<TextBox Height="23" HorizontalAlignment="Left" Margin="12,12,0,0" Name="textBox2"
    Text="{Binding ElementName=calendar1, Path=SelectedDate, Mode=OneWay}"
    VerticalAlignment="Top" Width="249" Language="de-DE" />
```
```

**HINWEIS:** Diese Variante steht auf höherer Ebene, d.h. dem Formular, zur Verfügung. Die Einstellung wird somit für alle untergeordneten Elemente übernommen.

Unsere dritte Variante nutzt die Möglichkeit, per StringFormat die Ausgabe gezielt an unsere Wünsche anzupassen:

```
```xml
<TextBox Height="23" HorizontalAlignment="Left" Margin="12,97,0,0" Name="textBox3"
    Text="{Binding ElementName=calendar1, Path=SelectedDate, Mode=OneWay,
    StringFormat=dd. MMM yyyy}" VerticalAlignment="Top" Width="249" />
```
```

Last but not least nutzen wir abschließend die Variante, deutsche Einstellung und Formatierung per StringFormat zu kombinieren:

```
```xml
<TextBox Height="23" HorizontalAlignment="Left" Language="de-DE" Margin="10,134,0,0"
    Name="textBox4" Text="{Binding ElementName=calendar1, Path=SelectedDate,
    Mode=OneWay, StringFormat=dd. MMM yyyy}" VerticalAlignment="Top" Width="249" />
</Grid>
</Window>
```
```

# # Test

Nach dem Start und der Auswahl eines Datums sollten Ihnen in den Textboxen die unterschiedlich formatierten Werte angezeigt werden:

![](bbox=[0.12, 0.71, 0.75, 0.93])