```
... async private void ComboBox_SelectionChanged(object sender, SelectionChangedEventArgs e)
{
Je nach gewähltem Wert legen wir diesen im Settings-Bereich der App ab:
if (ComboBox1.SelectedIndex == 0)
ApplicationData.Current.LocalSettings.Values["MyTheme"] = "Light";
else
ApplicationData.Current.LocalSettings.Values["MyTheme"] = "Dark";
Nachfolgend informieren wir den Anwender, dass die App neu gestartet werden muss:
MessageDialog dlg = new MessageDialog(
"Die App muss neu gestartet werden! App jetzt beenden?", "Hinweis");
dlg.Commands.Add(new UICommand("Ja"));
dlg.Commands.Add(new UICommand("Mein"));
var cmd = await dlg.ShowAsync();
Ist der Nutzer einverstanden, beenden wir die App:
if (cmd.Label == "ja")
Application.Current.Exit();
...
```

# Quellcode (App.xaml.cs)

Mit dem Speichern der Einstellungen ist es nicht getan, wir müssen das Theme auch zuweisen und das geht nun einmal nur im Konstruktor der App-Klasse:

```
using Windows.Storage;
namespace Theme_Wechsel
{
    sealed partial class App : Application
    {
        ApplicationDataContainer settings = ApplicationData.Current.LocalSettings;
        public App()
        {
```

Ist ein entsprechender Eintrag vorhanden, lesen wir diesen aus und setzen die Eigenschaft RequestedTheme:

```
if (settings.Values.ContainsKey("MyTheme"))
{
    if (settings.Values["MyTheme"].ToString() == "Light")
    this.RequestedTheme = ApplicationTheme.Light;
    else
    this.RequestedTheme = ApplicationTheme.Dark;
}
```