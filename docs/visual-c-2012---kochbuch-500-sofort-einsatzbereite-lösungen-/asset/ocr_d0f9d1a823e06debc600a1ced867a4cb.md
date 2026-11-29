```
DataContext mit Verweis auf den Datendienst erzeugen:
svcContext = new ServiceReference1.NorthwindEntities(
    new Uri("WcfDataService1.svc", UriKind.Relative));
Da ein synchroner Zugriff nicht möglich ist, erzeugen wir eine DataServiceQuery:
DataServiceQuery<ServiceReference1.Products> query = svcContext.Products;
Diese wird asynchron ausgeführt:
query.BeginExecute(new AsyncCallback(r =>
{
Zuweisen der Rückgabedaten:
    dataGrid1.ItemsSource = query.EndExecute(r).ToList();
}), null);
...
```

Wie Sie sehen verwenden wir einen Lambda-Ausdruck für das Ende der asynchronen Operation, mit dem wir den Rückgabewert von EndExecute dem DataGrid als ItemsSource zuweisen.

Damit steht einem Test der Anwendung nichts mehr im Weg. Auch hier sollte nach kurzer Wartezeit (etwas mehr als bei den Webdiensten) ein gefülltes DataGrid angezeigt werden.

# Bearbeiten der Daten

Doch wie sieht es eigentlich mit dem Bearbeiten der Daten aus? Auch das ist jetzt kein Problem mehr. Statt am Server, d.h. am WCF Data Service, herumzudoktern und endlose Erweiterungen vorzunehmen genügt es, wenn wir den Client entsprechend erweitern, der Datendienst verfügt bereits über die nötige Funktionalität.

Wir hatten ja bereits eine entsprechende Ereignisprozedur (RowEditEnded) für das DataGrid vorgesehen, kommen wir also jetzt zur Implementierung:

```
private void dataGrid1_RowEditEnded(object sender, DataGridRowEditEndedEventArgs e)
{
```

Zunächst benötigen wir den bearbeiteten Artikel, d.h. die Products-Instanz der bearbeiteten Zeile:

```
ServiceReference1.Products p = (dataGrid1.ItemsSource as List<ServiceReference1.Products>)[e.Row.GetIndex()];
```

HINWEIS: Mit Bezug auf die Ereignisparameter können Sie obiges schlecht lesbares Konstrukt verwenden, es geht aber alternativ auch so:

```
ServiceReference1.Products p = (dataGrid1.SelectedItem as ServiceReference1.Products);
```