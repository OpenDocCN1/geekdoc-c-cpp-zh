```
MessageBox.Show(ex.Message, "Fehler");
        }
    }
}
```

# # Test

Klicken Sie auf die Anzeigen-Schaltfläche, um das DataSet anzuzeigen. Nehmen Sie dann einige Änderungen direkt im DataGridView vor, fügen Sie Datensätze hinzu (dazu an das Ende des DataGridView scrollen), oder löschen Sie Datensätze (mit Entf-Taste, vorher komplette Zeile markieren). Klicken Sie auf Aktualisieren, um die Änderungen in die Datenbank zu übertragen.

![](bbox=[0.12, 0.35, 0.65, 0.57])

HINWEIS: Lassen Sie sich erneut die Artikel anzeigen, um sich davon zu überzeugen, dass alle Änderungen tatsächlich in der Datenbank gelandet sind.

# # Bemerkungen

+   - Der Code zur Formatierung der Einzelpreis-Spalte des DataGridView wurde hier nicht abgedruckt.
+   - Es ist auch möglich, mehrere Datensätze hintereinander zu ändern, hinzuzufügen bzw. zu löschen, bevor der Abgleich mit der Datenbank erfolgt.
+   - In der Regel werden Sie nur die von Ihnen selbst hinzugefügten Datensätze löschen können, da die Original-Datensätze in Relationen zu anderen Tabellen eingebunden sind.
+   - Für jede zu einem DataSet neu hinzugefügte Zeile gilt die Eigenschaft RowState = Added. Beim Aufruf der Update-Methode des DataAdapter werden all diese Zeilen gesucht und entsprechend dem InsertCommand-Objekt gekapselten INSERT-Befehl zur Datenbank hinzugefügt. Analoges gilt für die Eigenschaften RowState = Modified und UPDATE bzw. RowState = Deleted und DELETE.