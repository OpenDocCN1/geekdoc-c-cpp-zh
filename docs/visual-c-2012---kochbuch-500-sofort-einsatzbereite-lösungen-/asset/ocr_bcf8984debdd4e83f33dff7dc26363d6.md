Legen Sie die Text-Eigenschaft der Validator-Controls mit "**" fest, den eigentlichen Meldungstext zeigen wir in einem ValidationSummary-Control unter dem GridView an.

```
GridView1 - Columns(3) - gehãlt
ItemTemplate
[Label]
AlternatingItemTemplate
EditItemTemplate
[Textbox] [Validator icon]
HeaderTemplate
FooterTemplate
SqlDataSource - SqlDataSource2
* Fehlermeldung 1
* Fehlermeldung 2
```

# Test

Ein Eingabetest bringt die gewünschten Meldungen auf den Bildschirm:

| id | vorname | nachname | gehalten | |
|---|---|---|---|---|
| 1 | Thomas | Gewannus | 2.500,000 | Bearbeiten |
| | Paul | | 50 | Aktualisieren |
| 35 | Otto | Hagel | 212,000 | Bearbeiten |
| 36 | Heinz | Berger | 212,000 | Bearbeiten |

+   * Geben Sie einen Namen an!
+   * Seien Sie nicht so geing beim Gehalt!