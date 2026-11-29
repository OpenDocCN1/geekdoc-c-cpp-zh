# Die Subtraktion:

```
private int subtrahiere(int op1, int op2)
{
    textBox3.Text = op1.ToString() + " - " + op2.ToString();
    return (op1 - op2);
}
```

# Das Multiplizieren:

```
private int multipliziere(int op1, int op2)
{
    textBox3.Text = op1.ToString() + " * " + op2.ToString();
    return (checked(op1 * op2)); // Überlaufsteuerung
}
```

# Die Integer-Division:

```
private int dividere(int op1, int op2)
{
    textBox3.Text = op1.ToString() + " / " + op2.ToString();
    return (op1 / op2);
}
```

# Die Restwert-Division:

```
private int modulo(int op1, int op2)
{
    textBox3.Text = op1.ToString() + " % " + op2.ToString();
    return (op1 % op2);
}
```

In Abhängigkeit vom angeklickten RadioButton führt die folgende Funktion die Operation aus bzw. liefert eine Fehlermeldung:

```
private int berechne(int op1, int op2)
{
    int res = 0;
    if (radioButton1.Checked) res = addiere(op1, op2);
    else if (radioButton2.Checked) res = subtrahiere(op1, op2);
    else if (radioButton3.Checked) res = multipliziere(op1, op2);
    else if (radioButton4.Checked) res = dividere(op1, op2);
    else if (radioButton5.Checked) res = modulo(op1, op2);
    else throw new InvalidOperationException("Kein Operator ausgewählt!");
    return res;
}
```

# Die Schaltfläche "Berechnen":

```
private void button1_Click(object sender, EventArgs e)
{
    try
    {

```