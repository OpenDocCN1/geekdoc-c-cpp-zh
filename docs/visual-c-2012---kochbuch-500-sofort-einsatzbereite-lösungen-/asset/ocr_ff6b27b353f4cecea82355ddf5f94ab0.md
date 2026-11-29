# # Test

Nach dem Start wird automatisch für die Spalte *Warenwert* eine Summe berechnet.

> > HINWEIS: Achtung, es handelt sich immer nur um die Summe der gerade dargestellten Zeilen (Paging). Möchten Sie eine Komplettsumme berechnen, sind Sie mit einer eigenen Abfrage besser bedient.

# ## Berechnungen im GridView realisieren

Gewinn in %: 10

| ArtikelNr | Artikelname | Einzelpreis | Lagerbestand | Auslaufartikel | Warenwert | VK |
|---|---|---|---|---|---|---|
| 1 | Chai | 18.0000 | 18 | ☐ | 324,00 € | 19,80 € |
| 2 | Chang | 19.0000 | 17 | ☐ | 323,00 € | 20,90 € |
| 3 | Aniseed Syrup | 112.0000 | 13 | ☐ | 1.456,00 € | 123,20 € |
| 4 | Chef Anton's Cajun Seasoning | 220.0000 | 53 | ☐ | 11.660,00 € | 242,00 € |
| 5 | Chef Anton's Gumbo Mix | 21.3500 | 0 | ☐ | 0,00 € | 23,49 € |
| | | | | **Summe:** | **13.763,00 €** | |
| | 1 2 3 4 5 6 7 8 9 10 ... | | | | | |

# ## R454 Währungswerte im GridView korrekt anzeigen

Sicher ist Ihnen bei den Rezepten RFehler: Referenz nicht gefunden und RFehler: Referenz nicht gefunden aufgefallen, dass die Darstellung von Währungswerten noch etwas zu wünschen übrig lässt. Die Änderung der DataFormatString-Eigenschaft für die jeweilige Tabellenspalte führt allerdings nicht zum Ziel, es wird immer nur ein normaler Gleitkommawert angezeigt:

Bevor Sie jetzt an sich selbst zweifeln, setzen Sie einfach die Eigenschaft HtmlEncode für die betreffenden Spalten auf False:

| Auslaufartikel | Warenwert | VK |
|---|---|---|
| ☐ | 324,00 € | 19,80 € |
| ☐ | 323,00 € | 20,90 € |
| ☐ | 1.456,00 € | 123,20 € |

Kleine Ursache, große Wirkung, aber jetzt dürfte es wie gewünscht funktionieren.