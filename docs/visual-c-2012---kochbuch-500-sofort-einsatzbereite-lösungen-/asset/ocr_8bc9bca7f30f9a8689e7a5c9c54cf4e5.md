Für die Detailtabelle genügt die SelectCommand-Eigenschaft, da hier nur angezeigt wird und andere Befehle nicht auszuführen sind (mit dem Konstruktor wird SelectCommand automatisch erstellt):

```
daPers = new OleDbDataAdapter(selStrPers, conn);
ds = new DataSet();
com.Open();
```

Ausführen der SELECT-Abfragen (Anlegen und Füllen der Tabellen):

```
daBest.Fill(ds, "Bestellungen");
daPers.Fill(ds, "Personal");
com.Close();
```

Anbinden der Hauptmaske an die Mastertabelle:

```
bindingsSourceBest.DataSource = ds.Tables["Bestellungen"];
label1.DataBindings.Add("Text", bindingSourceBest, "BestellNr");
textBox1.DataBindings.Add("Text", bindingSourceBest, "KundenCode");
textBox2.DataBindings.Add("Text", bindingSourceBest, "Bestelldatum");
textBox3.DataBindings.Add("Text", bindingSourceBest, "Empfänger");
textBox4.DataBindings.Add("Text", bindingSourceBest, "Frachtkosten");
```

Anbinden der Detaildaten an die ComboBox:

```
bindingsSourcePers.DataSource = ds.Tables["Personal"];
comboBox1.DataSource = bindingSourcePers;
comboBox1.DisplayMember = "Nachname";
comboBox1.ValueMember = "PersonalNr";
```

Verbinden der ComboBox mit der Mastertabelle:

```
comboBox1.DataBindings.Add("SelectedValue", bindingSourceBest, "PersonalNr");
```

Weitere Detaildaten anzeigen:

```
label6.DataBindings.Add("Text", bindingSourceBest, "Vorname");
label17.DataBindings.Add("Text", bindingSourceBest, "PersonalNr");
label18.DataBindings.Add("Text", bindingSourceBest, "Funktion");
```

Der entscheidende Moment schlägt dann, wenn das Update gegen die Datenbank zu fahren ist:

```
private void toolStripButton1_Click(object sender, EventArgs e)
{
 bindingSourceBest.EndEdit();
 try
```

Geänderte Masterdaten werden vom DataSet in die Datenbank übertragen:

```
daBest.Update(ds, "Bestellungen");
catch (Exception ex)
{
```