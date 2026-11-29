Ist diese vorhanden:

```
if (creds == null)
{
```

bestimmen wir den Nutzernamen:

```
string username = creds.UserName;
```

Das Abrufen des Passworts gestaltet sich etwas aufwändiger:

```
string password = vault.Retrieve("Password-App", username).Password;
ListBox1.Items.Add("Gespeicherte Daten:");
ListBox1.Items.Add("Username: " + username);
ListBox1.Items.Add("Password: " + password);
}
catch (Exception)
{
ListBox1.Items.Add("Keine Daten vorhanden!");
}
```

Das eigentliche Speichern der Daten:

```
private void Button_Click_2(object sender, RoutedEventArgs e)
{
PasswordVault vault = new PasswordVault();
}
```

Hier werden die Credentials übergeben:

```
vault.Add(new PasswordCredential("Password-App", TextBox1.Text, TextBox2.Text));
```

Löschen der Daten:

```
private void Button_Click_3(object sender, RoutedEventArgs e)
{
PasswordVault vault = new PasswordVault();
try
{
```

Gelöscht wird über den Ressourcenamen und den Namen:

```
var creds = vault.FindAllByResource("Password-App").FirstOrDefault();
if (creds == null)
{
vault.Remove(vault.Retrieve("Password-App", creds.UserName));
}
catch (Exception)
{
}
```

...