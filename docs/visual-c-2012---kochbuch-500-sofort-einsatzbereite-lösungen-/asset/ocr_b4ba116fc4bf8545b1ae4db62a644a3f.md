```
und mit den Positionsdaten aktualisieren:
websitelocal = websitelocal.Replace("Latitude",
pos.Coordinate.Latitude.ToString()).Replace(",", "."));
websitelocal = websitelocal.Replace("Longitude",
pos.Coordinate.Longitude.ToString()).Replace(",", "."));

Wir zeigen die HTML-Seite an:
WebView1.NavigateToString(websitelocal);
});
}
```

> HINWEIS: Innerhalb der HTML-Seite befindet sich ein IFrame, der beim Abrufen mit den Google-Kartendaten gefüllt wird.

# Quelltext (Google.html)

Die HTML-Seite für die Anzeige der Google-Maps-Karten:

```
<!DOCTYPE html>
<html lang="en" xmlns="http://www.w3.org/1999/xhtml">
<head><meta charset="utf-8" /></head><title></title>
<body>
<iframe width="Width" height="Height" frameborder="0" scrolling="no" marginheight="0"
marginwidth="0" src="https://maps.google.de/maps?q=LatLong">
frameborder="0" scrolling="no" marginheight="0" marginwidth="0" src="https://maps.google.de/maps?q=LatLong&output=embed"></iframe>
</body>
</html>
```

Sie können den IFrame-Code jederzeit anpassen und über die vielen Parameter beispielsweise steuern, welche Kartenansicht Google liefert, ob Hinweise eingeblendet werden etc.

> HINWEIS: Mehr Informationen dazu finden Sie in der Google-Maps-API.

# Test

Starten Sie die App am besten gleich im Simulator. Eine mögliche Frage des Systems, ob der Zugriff auf die Standortinformationen zulässig ist, beantworten Sie bitte mit Ja. Optional können Sie diese Einstellung jederzeit über das Einstellungen-Panel (Berechtigungen/Datenschutz/Position) vornehmen.

Nachfolgend klicken Sie im Simulator auf die Taste zum Festlegen der aktuellen Position. Für die Mitte von Berlin können Sie folgende Daten nutzen: