Diese Lösung ist also suboptimal, wir müssen schon etwas mehr Zeit investieren.

Genau für diesen Einsatzzweck haben die Microsoft-Programmierer die PasswordVault-Klasse entwickelt. Diese bietet nicht nur die Möglichkeit, eine Name/Passwort-Kombination verschlüsselt zu speichern. Arbeiten Sie mit einer Livid-Anmeldung, und ist die entsprechende Funktion in den Systemeinstellungen freigeschaltet, können Anmeldedaten auch über mehrere Geräte geteilt werden.

# ## Oberfläche

Die zu speichernden Daten sollen aus Eingabefeldern stammen, wir entwerfen also eine einfache App-Oberfläche mit zwei TextBoxen:

```
```
...
<ScrollViewer VerticalScrollBarVisibility="Auto" HorizontalScrollBarVisibility="Auto"
    Grid.Row="1" ZoomMode="Disabled">
    <StackPanel Margin="120,50,50,80" Name="MainStack">
        <StackPanel Orientation="Horizontal">
            <TextBlock Style="StaticResource BasicTextStyle">Username:</TextBlock>
            <TextBox Name="TextBox1" Margin="30,30,30,80" Width="200"/>
            <TextBlock Style="StaticResource BasicTextStyle">Passwort:</TextBlock>
            <TextBox Name="TextBox2" Margin="30,30,30,80" Width="200"/>
            <Button Click="Button_Click">Daten sichern</Button>
        </StackPanel>
        <ListBox Name="ListBox1" Margin="0,30,0,0"/>
        <Button Click="Button_Click3">Daten löschen</Button>
    </StackPanel>
</ScrollViewer>
...
```
```

# ## Quelltext

Einbinden des erforderlichen Namespace:

```
```
...
using Windows.Security.Credentials;
...
public BasicPage1()
{
    this.InitializeComponent();
}
```
```

Mit dem Laden der Seite versuchen wir bereits vorhandene Daten zu lesen:

```
```
PasswordVault vault = new PasswordVault();
try
{
```
```

Wir rufen zunächst die Ressource über ihren Namen ab:

```
```
var creds = vault.FindAllByResource("Passwort-App").FirstOrDefault();
```
```