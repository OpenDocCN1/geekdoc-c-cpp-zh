# Oberfläche Form2

Mit Form2 realisieren wir die Auswahl des jeweiligen Landeinstellung, fügen Sie eine Combo-Box mit zwei Einträgen (Deutschland, USA) sowie einen Button hinzu

![](bbox=[0.113, 0.203, 0.513, 0.363])

# Quelltext Form2

```
public partial class Form2 : Form
{
```

Je nach Auswahl in der ComboBox setzen wir die Spracheinstellungen für Form1 ein und übergeben diese an die Konstruktor:

```
private void button1_Click(object sender, EventArgs e)
{
 string ci;
```

Hier können Sie weitere Unterscheidungen realisieren:

```
switch (comboBox1.SelectedIndex)
{
 case 1:
 ci = "en-US";
 break;
 default:
 ci = "de-DE";
 break;
}
 Form1 frm = new Form1(ci);
 frm.Show();
}
```

Die Default-Einstellung für unser Projekt festlegen:

```
private void Form2_Load(object sender, EventArgs e)
{
 comboBox1.SelectedIndex = 0;
}
```