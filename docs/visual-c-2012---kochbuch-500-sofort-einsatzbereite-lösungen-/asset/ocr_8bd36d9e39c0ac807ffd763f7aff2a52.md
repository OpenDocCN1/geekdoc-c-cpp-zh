```
reportViewer1.LocalReport.ReportEmbeddedResource =
    "WindowsFormsApplication1.Einstellungen.rdlc";
}
comboBox1.SelectedIndex = 0;
```

Zum Kern des Rezepts kommen wir jetzt jetzt, denn der Parameter wird in der ComboBox ausgewählt und zugewiesen, anschließend wird die Report-Anzeige aktualisiert:

```
private void comboBox1_SelectedValueChanged(object sender, EventArgs e)
{
    ReportParameter[] prms = { new ReportParameter("prmSortField", comboBox1.Text) };
    reportViewer1.LocalReport.SetParameters(prms);
    this.reportViewer1.RefreshReport();
}
```

# Test

![](bbox=[0.123, 0.415, 0.875, 0.632])

# R492 Im Bericht filtern

Ein Bericht soll die von einem bestimmten Kunden aufgegebenen Bestellungen anzeigen, wobei vorher der KundenCode vom Anwender abzufragen ist. Außerdem soll es möglich sein, nur die Bestellungen aufzurufen, deren Frachtkosten einen bestimmten Betrag überschreiten.

Ähnlich wie beim Sortieren (siehe Vorgängerrezept) haben wir hier zwei Möglichkeiten: unveränderliches Filter oder flexibles Filter unter Verwendung eines Parameters. Letztere Variante soll Gegenstand dieses Rezepts sein.

# Oberfläche

Auf dem Startformular Form1 finden ein ReportViewer, eine ComboBox und eine TextBox ihren Platz. Füllen Sie die Items-Auflistung der ComboBox mit einigen KundenCodes.