# Oberfläche

Die Eingabemaske bedarf wohl kaum weiterer Erklärungen:

![](bbox=[0.12, 0.19, 0.51, 0.41])

Verbinden Sie im Eigenschaftenfenster die BindingSource-Eigenschaft von bindingNavigator1 mit bindingSource1!

# Quellcode für Klasse CPerson

```
Die Personendaten sind in Objekten abgelegt, die aus der Klasse CPerson erzeugt werden:
public class CPerson
{

Die Zustandsvariablen:

private string _vorname, _nachname;
private DateTime _geburt;
private bool _student;

Ein Konstruktor initialisiert die Zustandsvariablen:

public CPerson(string vorname, string nachname, string geburt, bool student)
{
 this._vorname = vorname;
 this._nachname = nachname;
 this._geburt = Convert.ToDateTime(geburt);
 this._student = student;
}

Die Zugriffsmethoden für die Eigenschaften:

public string Vorname
{
 get (return this._vorname;)
```