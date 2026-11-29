![](bbox=[0.12, 0.12, 0.81, 0.33])

# Quellcode

```
using System.Data.OleDb;
public partial class Form1 : Form
{

```

Zwei globale Variablen (für Verbindungszeichenfolge und SQL-Abfrage) sollen die in den Anwendungseinstellungen gespeicherten Werte entgegennehmen:

```
private string connStr = null;
private string sqlStr = null;
```

Hinter dem Button Mit Access-DB verbinden liegt der Code zum Auslesen der entsprechenden Anwendungseinstellungen:

```
private void button1_Click(object sender, EventArgs e)
{
    connStr = Properties.Settings.Default.NordwindConn;
    sqlStr = Properties.Settings.Default.NordwindSQL;
    connect();
}
```

Die Verbindung zur Datenbank und die Anzeige im Datenritter:

```
private void connect()
{
    OleDbConnection conn = new OleDbConnection(connStr);
    OleDbDataAdapter da = new OleDbDataAdapter(sqlStr, conn);
    DataTable dt = new DataTable();
    try
    {
        conn.Open();
        da.Fill(dt);
        dataGridView1.DataSource = dt;
    }
}
```