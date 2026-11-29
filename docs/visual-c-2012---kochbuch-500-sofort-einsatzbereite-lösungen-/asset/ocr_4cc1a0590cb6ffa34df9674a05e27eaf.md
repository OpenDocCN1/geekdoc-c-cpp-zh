Da zu Beginn kein Eintrag markiert ist, soll die Übertragen-Schaltfläche zunächst gesperrt bleiben:

```
```
button1.Enabled = false;
}
```
```

Das ItemCheck-Event der CheckedListBox wird dann ausgelöst, wenn man auf ein Kontrollkästchen klickt. Wir verwenden es, um den "Übertragen"-Button zu aktivieren, falls mindestens ein neuer Eintrag vorhanden ist:

```
```
private void checkedListBox1_ItemCheck(object sender, ItemCheckEventArgs e)
{
    if (e.NewValue == CheckState.Unchecked)
    {
        if (checkedListBox1.CheckedItems.Count == 1)
            button1.Enabled = false;
    }
    else
        button1.Enabled = true;
}
```
```

Durch Klick auf den Übertragen-Button werden alle markierten Einträge nach rechts in die ListBox übernommen und dort angezeigt:

```
```
private void button1_Click(object sender, EventArgs e)
{
    listBox1.Items.Clear();
    for (int i = 0; i < checkedListBox1.CheckedItems.Count; i++)
        listBox1.Items.Add(checkedListBox1.CheckedItems[i]);
    button1.Enabled = false;
}
```
```

Weitere Einträge können über die TextBox zur CheckedListBox hinzugefügt werden. Dazu dient der "Hinzufügen"-Button. Die Contains-Methode erlaubt eine Prüfung, ob der Eintrag bereits in der Liste vorhanden ist.

Ein Kontrollkästchen kann die drei Zustände Checked, UnChecked oder Indeterminate annehmen, welche Bestandteile der CheckState-Enumeration sind. Wir wollen einem neu hinzugefügten Eintrag den Zwischenzustand Indeterminate vorordnen:

```
```
private void button2_Click(object sender, EventArgs e)
{
    if (textBox1.Text != String.Empty)
    {
        if (checkedListBox1.Items.Contains(textBox1.Text) == false)
            checkedListBox1.Items.Add(textBox1.Text, CheckState.Indeterminate);
        else
        {
            MessageBox.Show(textBox1.Text + " ist bereits vorhanden!");
            textBox1.Text = String.Empty;
        }
    }
}
```
```