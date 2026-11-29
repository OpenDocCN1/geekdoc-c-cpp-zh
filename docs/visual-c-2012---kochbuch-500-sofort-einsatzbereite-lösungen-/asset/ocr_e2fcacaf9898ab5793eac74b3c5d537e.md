```
BindingSource bs = new BindingSource();
dv = new DataView(dt);;
bs.DataSource = dv;
dataGridView1.DataSource = bs;
}
```

Über die Bearbeiten-Schaltfläche wird das DataRowView-Objekt der aktuellen Zeile des DataGridView an das Detailformular Form2 zum Editieren weitergereicht:

```
private void button1_Click(object sender, EventArgs e)
{
 drv = dv[dataGridView1.CurrentRow.Index];
 Form2 f2 = new Form2();
 f2.editKunde(drv);
 f2.Disopse();
}
```

Ähnlich funktioniert der Code hinter der Neu-Schaltfläche:

```
private void button2_Click(object sender, EventArgs e)
{
 drv = dv.AddNew();
 Form2 f2 = new Form2();
 f2.editKunde(drv);
 f2.Disopse();
}
```

Die Speichern-Schaltfläche, über welche die geänderten Datensätze der DataTable in die Nordwind-Datenbank zurück geschrieben werden:

```
private void button4_Click(object sender, EventArgs e)
{
 DataTable dt1 = dt.GetChanges(); // geänderte Datensätze ermitteln
 if ((dt1=null))
 {
 try
 {
 conn.Open();
 int m = da.Update(dt1); // Datenbank-Update ausführen
 string s = "Anzahl der Änderungen: " + m.ToString();
 MessageBox.Show(s, "Speichern war erfolgreich", MessageBoxButtons.OK,
 MessageBoxIcon.Information);
 dt.AcceptChanges();
 }
 catch (Exception ex)
 {
 MessageBox.Show(ex.Message, "Speichern fehlgeschlagen!", MessageBoxButtons.OK,
 MessageBoxIcon.Information);
 dt.RejectChanges();
 }
 }
```