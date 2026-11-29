# Test

![](bbox=[0.11, 0.16, 0.68, 0.42])

# R304 Texte gedreht ausgeben

Wer sich in der Vor-.NET-Aria mit der Ausgabe von gedrehtem Text beschäftigt hat, wird sich vielleicht mit einem leichten Ächzen und Stöhnen an den Aufwand erinnern. Wesentlich einfacher geht es mit GDI+.

# Oberfläche

Nur ein Windows Form.

# Quelltext

```
public partial class Form1 : Form
{

```

Zur Abwechslung überschreiben wir die OnPaint-Methode, Sie können jedoch auch die anderen Varianten, wie in R12.1 gezeigt, verwenden:

```
protected override void OnPaint(PaintEventArgs e)
{
string s = "Gedrehter Text ...";
Font f;

```

Wir verschieben zunächst das Koordinatensystem in die Mitte des Fensters:

```
e.Graphics.TranslateTransform(this.ClientSize.Width / 2,
this.ClientSize.Height / 2);
```