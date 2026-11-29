```
<UserControl x:Class="Server.MainPage"
...
d:DesignHeight="268" d:DesignWidth="480" Loaded="UserControl_Loaded">
<Grid x:Name="LayoutRoot" Background="Yellow">
<TextBlock HorizontalAlignment="Left" Margin="16,14" Name="textBlock1" Text="Server"
Width="367" FontSize="28" />
<TextBox Height="28" HorizontalAlignment="Left" Margin="16,57,0,0" Name="textBox1"
VerticalAlignment="Top" Width="363" KeyDown="textBox1_KeyDown" />
<ListBox Height="158" HorizontalAlignment="Left" Margin="16,97,0,0" Name="listBox1"
VerticalAlignment="Top" Width="363" />
</Grid>
</UserControl>
```

# Quelltext

Namespace einbinden:

```
using System.Windows.Messaging;
```

```
...
```

```
public partial class MainPage : UserControl
{
```

Zunächst unser LocalMessageSender-Objekt erstellen, dabei müssen wir den Namen des Empfängers festlegen:

```
LocalMessageSender messageSender = new LocalMessageSender("xyz");
```

```
...
```

Wir weisen die Ereignisroutine für den Datenempfang (Quittung) zu:

```
private void UserControl_Loaded(object sender, RoutedEventArgs e)
{
    messageSender.SendCompleted += messageSender_SendCompleted;
}
```

Hier die Ereignisroutine (eventuell sollten Sie eine Fehlerbehandlung einplanen, wenn der Datentransfer fehl schlägt):

```
void messageSender_SendCompleted(object sender, SendCompletedEventArgs e)
{
    if (!listBox1.Items.Insert(0, "Antwort: \"" + e.Response + "\""));
}
```

Mit dem Klick auf die Enter-Taste senden wir den Inhalt der TextBox:

```
private void TextBox_KeyDown(object sender, KeyEventArgs e)
{
    if (e.Key == Key.Enter)
    {
        listBox1.Items.Insert(0, "Message: \"" + textBox1.Text + "\"");
        messageSender.SendAsync(textBox1.Text);
    }
}
```