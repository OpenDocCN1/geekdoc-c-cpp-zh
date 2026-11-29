```
_wert = 50;
```

Das Ereignis wird ausgelöst und die geprüften Daten werden mitgegeben:

```
if (this.NumberChanged != null)
    this.NumberChanged(this, new CInfoChangedEventArgs(_wert));
}
```

Die Daten von den Eingabeformularen werden empfangen:

```
public void updateNumber(object sender, CInfoChangedEventArgs e)
{
    OnNumberChanged(e.Info);
}
```

# Form1 und Form2

Zu beiden Formularen ist ein Ereignis InputChanged hinzuzufügen, welches innerhalb der standardmäßigen KeyUp-Eventhandlers der TextBox ausgelöst wird und dem der Inhalt der TextBox übergeben wird:

```
public partial class Form1 : Form
{
    ...
}
```

Daten anzeigen:

```
public void updateDisplay(object sender, CInfoChangedEventArgs e)
{
    textBox1.Text = e.Info;
}
```

Ereignis deklarieren:

```
public event InfoChangedHandler InputChanged;

private void textBox1_Keyup(object sender, KeyEventArgs e)
{
}
```

Ereignis auslösen, dabei Daten übergeben:

```
if (this.InputChanged != null)
    this.InputChanged(this, new CInfoChangedEventArgs(textBox1.Text));
}
```

# MainForm

```
public partial class MainForm : Form
{
    private CDate daten = new CDate();
    private Form1 frm1 = new Form1();
```