```
```csharp
s += "Lagerbestand danach: " + e.Row["Lagerbestand"].ToString() + Crlf + Crlf;
}
```
```

# Der Eventhandler für RowUpdated:

```
```csharp
private void onRowUpdated(object sender, OleDbRowUpdatedEventArgs e)
{
 s += "Ereignis: " + e.StatementType.ToString() + Crlf;
 s += "Artikel-Nr. " + e.Row["ArtikelNm"].ToString() + Crlf;
 if (e.Status == UpdateStatus.ErrorsOccurred)
 {
 s += "Fehler!" + Crlf;
 }
 else
 {
 s += "Update erfolgreich!" + Crlf + Crlf;
 }
 label1.Text = s; s = "";
}
```
```

# Die Routine zum Verändern des Lagerbestands:

```
```csharp
private void changeStock(int z)
{
 try
 {
 }
```
```

# Die erste (und einzige) Zeile der DataTable:

```
```csharp
DataRow dr = dt.Rows[0];
 int i = Convert.ToInt32(dr["Lagerbestand"]);
 dt.Rows[0]["Lagerbestand"] = i + z;
 da.Update(dt);
 }
 catch(Exception ex)
 {
 MessageBox.Show(ex.Message); }
}
```
```

# Lagerbestand erhöhen:

```
```csharp
private void button1_Click(object sender, System.EventArgs e)
{
 changeStock(1);
}
```
```

# Lagerbestand verringern:

```
```csharp
private void button2_Click(object sender, System.EventArgs e)
{
 changeStock(-1);
}
}
```
```