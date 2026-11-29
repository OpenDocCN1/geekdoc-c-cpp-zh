# Oberfläche

Erstellen Sie eine neue App und fügen Sie in das Startformular folgenden XAML-Code ein:

```
...
<StackPanel Margin="120,50,50,50">
<StackPanel Orientation="Horizontal">
<TextBlock Style="{StaticResource BasicTextStyle}" Margin="0,0,20,0"
Width="100" Adresse="/TextBlock>
<TextBox Name="TextBox1" Width="200"/>
<Button Click="Button_Click_1">Aus Adressbuch/Button>
</StackPanel>
<StackPanel Orientation="Horizontal" Margin="0,20,0,20">
<TextBlock Style="{StaticResource BasicTextStyle}" Margin="0,0,20,0"
Width="100" Betreff: "/TextBlock>
<TextBox Name="TextBox2" Width="200"/>
</StackPanel>
<StackPanel Orientation="Horizontal" Margin="0,0,0,20">
<TextBlock Style="{StaticResource BasicTextStyle}" Margin="0,0,20,0"
Width="100" Betreff: "/TextBlock>
<TextBox Name="TextBox3" Width="600" Height="100" AcceptsReturn="True"/>
</StackPanel>
<Button Click="Button_Click_3">Senden/Button>
</StackPanel>
...
```

Die resultierende Oberfläche sehen Sie in der Laufzeitansicht.

# Quelltext

```
...
using Windows.ApplicationModel.Contacts;
...
```

Die Auswahl einer E-Mailadresse per ContactPicker (optional können Sie die Adresse natürlich auch direkt in die TextBox eintragen):

```
private async void Button_Click_2(object sender, RoutedEventArgs e)
{
ContactPicker picker = new ContactPicker();
var contact = await picker.PickSingleContactAsync();
var mail = contact.Emails.FirstOrDefault();
if (mail != null) TextBox1.Text= mail.Value;
}
```

Der Aufruf der Protokollverknüpfung:

```
private async void Button_Click_3(object sender, RoutedEventArgs e)
{

```