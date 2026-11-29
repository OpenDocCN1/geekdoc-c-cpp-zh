# BEISPIEL: Navigation zu einer bestimmten Seite

```
private void Button_Click(object sender, RoutedEventArgs e)
{
    NavigationService.Navigate(new Uri("Page2.xaml", UriKind.Relative));
}
```

# BEISPIEL: Rücksprung auf die vorhergehende Seite

```
private void Button_Click(object sender, RoutedEventArgs e)
{
    NavigationService.GoBack();
}
```

# BEISPIEL: Sprung auf eine selbst instanzierte Seite (Aufruf eines parametrierten Konstruktors)

```
private void Button_Click(object sender, RoutedEventArgs e)
{
    Page3 p3 = new Page3(this);
    NavigationService.Navigate(p3);
}
```

# Verwendung von Cookies

Oh je, die guten alten Cookies sind wieder aktuell! Doch gerade in Web-Anwendungen, die aus verschiedenen Anwendungstypen bestehen (ASP, ASPX, WPF), kommt es auf eine gemeinsame Form des Datenaustauschs an.

WPF-Browseranwendungen bieten an dieser Stelle ebenfalls eine Unterstützung für das Lesen und Schreiben von Cookies über die Application-Klasse.

# BEISPIEL: Schreiben von Cookies

```
...
    try
    {
    Zwei Cookies mit Ablaufdatum (beachten Sie die korrekte Datumsübergabe):
        Application.SetCookie(BrowserInteropHelper.Source,
            "Cookie=Hier kommen die Infos; Expires=Sat,31-Dec-2012 00:00:00 GMT");
        Application.SetCookie(BrowserInteropHelper.Source,
            "Cookie2=Noch mehr Text; Expires=Sat,31-Dec-2012 00:00:00 GMT");
    Ein Session-Cookie:
        Application.SetCookie(BrowserInteropHelper.Source,
            "SessionCookie=Nur für diese Sitzung");
        }
```