# ## Bemerkungen

Auf die Verwendung gemeinsamer Eventhandler wird eingegangen in

+   - R77 Tastatureingaben für mehrere TextBoxen filtern

Ähnliche Problemlösungen werden erörtert in

+   - R89 Mit dem ErrorProvider arbeiten

+   - R90 Eingaben validieren

# # R75 Die Schrifteigenschaften einer TextBox ändern

Sie können zwar die Schriftgröße einer TextBox lesen:

```
```
MessageBox.Show(textBox1.Font.Size.ToString()); // zeigt z. B. 8,25
```
```

Ein direktes Zuweisen/Ändern der Schriftgröße ist allerdings nicht möglich, da diese Eigenschaft schreibgeschützt ist:

```
```
textBox1.Font.Size = 12; // Fehler (read only)
```
```

oder

```
```
textBox1.Font.Size = textBox2.Font.Size; // Fehler (read only)
```
```

Die Lösung liegt im Font-Objekt begründet:

```
```
textBox1.Font = new Font(textBox1.Font.Name, 12);
```
```

Sie können auch mehrere Eigenschaften des Font-Objekts gleichzeitig per Code ändern oder, wie es die vorliegende Demo zeigen wird, auch einen FontDialog verwenden.

# ## Oberfläche

Auf das Startformular einer Windows Forms-Anwendung setzen Sie eine TextBox (Eigenschaft MultiLine = True), drei Buttons und eine FontDialog-Komponente, die ihren Platz nicht auf dem Formular, sondern im Komponentenfach unterhalb des Designers einnimmt.

# ## Quellcode

```
```
public partial class Form1 : Form
{
```
```

Diese Variable soll den Font speichern, wie er bei Programmbeginn vorhanden ist:

```
```
private Font fnt;
```
```