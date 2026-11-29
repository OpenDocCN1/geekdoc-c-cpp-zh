Nach dem Schließen des Connection-Objekts erfolgt die Anzeige des Tabelleninhalts im DataGridView:

```
dataGridView1.DataSource = ds;
dataGridView1.DataMember = "SalesByDate";
}
```

Zumindest die Subtotal-Spalte sollte eine ordentliche Euro-Formatierung erhalten, was allerdings einigen Aufwand erfordert:

```
private void button2_Click(object sender, EventArgs e)
{
    dataGridView1.Columns.Remove("Subtotal");
    DataGridViewTextBoxColumn tbc = new DataGridViewTextBoxColumn();
    tbc.DataPropertyName = "Subtotal";
    tbc.HeaderText = "Subtotal";
    tbc.Width = 80;
    tbc.DefaultCellStyle.Format = "c";
    tbc.DefaultCellStyle.Alignment = DataGridViewContentAlignment.MiddleRight;
    tbc.DisplayIndex = 2;
    dataGridView1.Columns.Add(tbc);
}
}
```

# Test

Ist die Verbindungszeichenfolge zum SQL Server korrekt, so dürfte sich Ihnen nach kurzer Wartezeit folgender Anblick bieten:

![](bbox=[0.112, 0.595, 0.835, 0.915])