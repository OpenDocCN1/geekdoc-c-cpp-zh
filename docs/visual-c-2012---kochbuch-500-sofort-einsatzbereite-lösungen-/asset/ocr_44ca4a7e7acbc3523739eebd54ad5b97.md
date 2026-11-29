# # R73 In einer TextBox suchen

In diesem Rezept erfahren Sie, wie Sie die IndexOf()-Methode der String-Klasse zum Suchen innerhalb eines Textes einsetzen. Außerdem wird gezeigt, wie man mit der SelectionStart- und SelectionLength-Eigenschaft einer TextBox bestimmte Textstellen markieren kann.

# ## Oberfläche

Neben dem Startformular benötigen wir im Wesentlichen zwei TextBoxen zur Eingabe eines Textes und eines Suchbegriffs, ein Label zum Melden des Suchergebnisses sowie einen Button zum Starten der Suche (siehe Laufzeitabbildung).

Setzen Sie die HideSelection-Eigenschaft von textBox1 auf False und MultiLine auf True.

# ## Quellcode

```
```csharp
public partial class Form1 : Form
{
    ...
}
```
```

Zwei globale Variablen für die Position des ersten Zeichens und die Länge der zu suchenden Zeichenfolge:

```
```csharp
private int pos, len;
```
```

Die folgenden Anfangsinitialisierungen dienen lediglich der Arbeitserleichterung:

```
```csharp
protected override void OnLoad(EventArgs e)
{
    textBox1.Text = "Willkommen in der Skatstadt Altenburg!";
    textBox2.Text = "Altenburg";
    label3.Text = String.Empty;
    pos = 0;
    button1.Select(); // Eingabefokus
    base.OnLoad(e);
}
```
```

Die Suche geht los:

```
```csharp
private void button1_Click(object sender, System.EventArgs e)
{
    if (pos == 0)
    // Suche starten
    pos = textBox1.Text.IndexOf(textBox2.Text, 0);
    else
    // Suche fortsetzen
}
```
```

Wenn am Ende angelangt, dann die Position auf den Anfang zurücksetzen:

```
```csharp
{
    if (pos > textBox1.Text.Length - 1) pos = -1; // Position zurücksetzen
    pos = textBox1.Text.IndexOf(textBox2.Text, pos + 1); // Suche ab pos fortsetzen
}
```
```