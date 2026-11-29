```
private void eingabeFilter(object absender, KeyPressEventArgs keyArgs)
{
    int asc = (int)keyArgs.KeyChar; // Ascii-Code ermitteln
    switch(asc)
    {
```

Diese Zeichen (Rücktaste, Komma, Punkt, 0 bis 9) sind zugelassen:

```
case 8: break; case 44: break; case 48: break; case 49: break; case 50: break;
        case 51: break; case 52: break; case 53: break; case 54: break; case 55: break;
        case 56: break; case 57: break;
```

Alle anderen Zeichen werden von der Ereignisbehandlung ausgeschlossen:

```
default:
            keyArgs.Handled = true; break; // Ereignis wird als quasi behandelt markiert
        }
    }
```

HINWEIS: Eine Tabelle über die ASCII-Codes der Tastatur entnehmen Sie dem Buchanhang!

Damit obige Methode den drei TextBoxen als KeyPress-Ereignisprozedur zugeordnet werden kann, sind bereits vorher (hier beim Laden des Formulars) die entsprechenden Anmeldungen vorzunehmen:

```
protected override void OnLoad(EventArgs e)
{
    textBox1.KeyPress += new KeyPressEventHandler(eingabeFilter);
```

Da Sie nun die ausführliche Schreibweise kennen, können wir uns bei den anderen beiden Anmeldungen etwas kürzer fassen:

```
textBox2.KeyPress += eingabeFilter;
    textBox3.KeyPress += eingabeFilter;
    }
```

Einfach hingegen ist das Ausführen der Addition:

```
private void button1_Click(object sender, EventArgs e)
{
    try
    {
        double d = Convert.ToDouble(textBox1.Text) + Convert.ToDouble(textBox2.Text) +
                   Convert.ToDouble(textBox3.Text);
        textBox4.Text = d.ToString();
    }
    catch (Exception ex)
    {
        MessageBox.Show(ex.ToString(), "Fehler");
    }
}
```