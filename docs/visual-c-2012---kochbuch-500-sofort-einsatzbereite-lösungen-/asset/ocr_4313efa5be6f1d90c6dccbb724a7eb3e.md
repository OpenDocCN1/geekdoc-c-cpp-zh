# R443 Auf den Fehlercode 404 reagieren

Von unzähligen Webseiten ist Ihnen sicher auch die überaus "beliebte" Fehlermeldung mit dem Code 404 (Seite nicht gefunden) in zweispätiger Erinnerung. Die Ursache ist meist der "Zahn der Zeit", Seiten werden umbenannt, verschoben oder einfach mal gelöscht, was beim Aufruf dieser Seite dann zu genannter Fehlermeldung durch den IIS führt:

![](bbox=[0.116, 0.253, 0.848, 0.503])

Abhilfe schaffen Sie entweder mit einer zentralen Fehlerbehandlung oder einer kleinen Erweiterung der Datei Web.Config.

# Variante 1: Alternative Fehlerseite einblenden

Mit Hilfe der Web.config können Sie für den Fall der Fälle eine alternative Seite definieren, die immer dann angezeigt wird, wenn

+   - ein Fehler auftritt (eine Grundvoraussetzung),
+   - keine ErrorPage definiert ist,
+   - customErrorsmode = "On" ist.

Sie können die Einstellung entweder in der Web.config selbst vornehmen

```
<customErrors defaultRedirect="~/Fehler.aspx" mode="On" />
```

oder Sie verwenden die ASP.NET-Konfiguration wie in der folgenden Abbildung gezeigt: