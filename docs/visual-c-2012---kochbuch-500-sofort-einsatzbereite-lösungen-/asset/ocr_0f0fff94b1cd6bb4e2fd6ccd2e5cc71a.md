Die BMI-Änderung (wir geben einen BMI-Wert vor und suchen das Gewicht):

```
protected void TextBox3_TextChanged(object sender, EventArgs e)
{
    bmi = Convert.ToSingle(TextBox3.Text);
    große = Convert.ToSingle(TextBox2.Text);
    gewicht = bmi * (große * große);
    TextBox1.Text = gewicht.ToString("0.00");
}
```

# Test

Nachdem Sie mit F5 gestartet haben, werden Sie zunächst mit der folgenden Dialogbox konfrontiert:

![](bbox=[0.12, 0.37, 0.82, 0.59])

Bestätigen Sie einfach mit OK, um eine neue Web.Config zu erzeugen und im Debug-Modus fortzufahren.

Nach einiger Zeit erscheint der Browser und die Seite mit der Adresse

```
http://localhost:50492/01l2e8o0BodyMassIndex/Default.aspx
```

wird angezeigt.

Sie werden feststellen, dass die Textboxen nicht sofort aktualisiert werden, sondern erst nachdem die Textbox den Fokus verliert, d.h., wenn Sie mit der Maus in eine andere Textbox klicken bzw. die Tab-Taste betätigen (siehe unten).

Wie der Berechnung zu entnehmen ist, beträgt der BMI des jüngeren Autors dieses Buchs 23,67, ein Zeichen dafür, dass Programmierern mit C# entgegen anders lautenden Gerüchten nicht dick macht ...