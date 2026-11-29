# Nun die Anfangsaktivitäten:

```
```csharp
public Form1()
{
    InitializeComponent();
}
```
```

# Die TextBox mit etwas Text füllen und diesen vervielfältigen:

```
```csharp
string s = "Dies ist ein Beispieltext, um Font-Änderungen zu demonstrieren! ";
for (int i = 1; i < 10; ++i)
    s += s;
textBox1.Text = s;
```
```

Die folgende Anweisung verhindert, dass nach dem Programmstart der gesamte Inhalt markiert ist.

```
```csharp
textBox1.SelectionStart = 0;
```
```

# Den Anfangsfont "merken":

```
```csharp
fnt = textBox1.Font;
```
```

# Die Schriftgröße auf 12pt ändern:

```
```csharp
private void button1_Click(object sender, EventArgs e)
{
    textBox1.Font = new Font(textBox1.Font.Name, 12);
}
```
```

# Mehrere Schrifteigenschaften gleichzeitig ändern (Schriftart "Arial", Schriftgröße von 16pt fett, kursiv und mit Unterstreichung):

```
```csharp
private void button2_Click(object sender, EventArgs e)
{
    textBox1.Font =
        new Font("Arial", 16f, FontStyle.Bold | FontStyle.Underline | FontStyle.Italic);
}
```
```

# Den FontDialog verwenden:

```
```csharp
private void button3_Click(object sender, EventArgs e)
{
    if (fontDialog1.ShowDialog() == DialogResult.OK)
        textBox1.Font = fontDialog1.Font;
}
```
```

# Auf den Anfangs-Font zurücksetzen:

```
```csharp
private void button4_Click(object sender, EventArgs e)
{
    textBox1.Font = fnt;
}
```
```