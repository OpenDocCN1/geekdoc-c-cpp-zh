```
cl.ParentWindow = win;
win.Content = cl;

Window anzeigen:

win.Show();
}
else

Alternativ eine Fehlermeldung anzeigen:

MessageBox.Show(
    "Funktioniert nur als Out-of-Browser-Anwendung mit höherer Vertrauensstellung");
}

Die Liste der geöffneten Fenster anzeigen:

private void Button_Click_2(object sender, RoutedEventArgs e)
{
    ListBox.Items.Clear();
    foreach (var w in Application.Current.Windows)
    {
        ListBox.Items.Add((w as Window).Title);
    }
}
```

# ## Oberfläche (SilverlightControl1)

Ein beliebiger Inhalt und eine Schaltfläche zum Schließen des Fensters.

# ## Quellcode (SilverlightControl1.xaml.cs)

```
public partial class SilverlightControl1 : UserControl
{

```

Unsere selbstdefinierte Eigenschaft ParentWindow:

```
private Window _parent;
public Window ParentWindow
{
    get { return _parent; }
    set { _parent = value; }
}
```

Nur mit Hilfe dieser Eigenschaft haben wir Zugriff auf das umgebende Fenster des UserControls und können so auch das Fenster schließen:

```
private void Button_Click_1(object sender, RoutedEventArgs e)
{

```