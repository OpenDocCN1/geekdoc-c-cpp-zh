
![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1482_0.png)

Die äquivalenten Polarkoordinaten liefern für das gleiche Beispiel einen Zeiger mit der Länge von ca. 1.746 und einem Winkel von ca. 256.76 Grad:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1482_1.png)

HINWEIS: Wenn Sie die Anzeige zwischen Rechteck- und Polarkoordinaten umgeschaltet haben, müssen Sie anschließend die Start-Schaltfläche klicken!

## Bemerkungen

- Man sieht einem objektorientierten Programm seine Herkunft nicht an. Die Vorteile liegen aber bekanntermaßen in der leichteren Lesbarkeit des Quellcodes ("sprechender" Code) und in der Wartbarkeit und Erweiterungsfähigkeit.

- Nicht der Endanwender, sondern der Entwickler zieht den größten Vorteil aus der OOP, da seine Arbeit übersichtlicher und transparenter wird!

- Beim Arbeiten mit Visual Studio informiert Sie die IntelliSense stets aktuell über die vorhandenen Klassenmitglieder und deren Signaturen.

- Ab .NET 4.0 wurde die Klasse System.Numerics.Complex eingeführt. Alle Versuche der Autoren, diese Klasse als Ersatz für CComplexN zu verwenden und den "Rechner für komplexe Zahlen" damit zu realisieren, scheiterten an unbefriedigenden und praxisfeindlichen Programmiermodell der Complex-Klasse. So sind die Eigenschaften Real und Imaginary schreibgeschützt und nur über den Konstruktor zuweisbar, die Polarkoordinaten hingegen können nur über eine statische Methode gesetzt werden. Der Code wird dadurch unnötig aufgebläht und verliert an Transparenz. Wir haben deshalb auf die Anwendung dieser Klasse verzichtet und bevorzugen weiterhin unsere "Eigenproduktion" CComplexN.

> HINWEIS: Wer mit der systemeigenen Klasse Complex dennoch experimentieren möchte, muss in der Regel vorher einen Verweis auf die System.Numerics.dll hinzufügen.

## R499 Formel-Rechner mit dem CodeDOM

Jeder, der in einer Mathematik-Ausbildung steht oder im Bereich wissenschaftlich-technischer Anwendungen arbeitet, hat sicher schon vor der Aufgabe gestanden, Berechnungen von Formelausdrücken durchzuführen, sei es um eine Werteliste zu erstellen oder um eine Diagramm auszudrücken.

Wer jetzt befürchtet, dafür erst einen aufwändigen Formelparser entwickeln zu müssen, den können wir beruhigen, denn unter .NET erlaubt das Code Document Object Model aus dem Namensraum System.CodeDOM eine verblüffend einfache Realisierungsmöglichkeit. Sie können den Quellcode einer .NET-Programmiersprache zur Laufzeit "zusammenbasteln", kompilieren und ausführen! Aus der so erzeugten Assembly kann mittels Reflexion die "zusammengebastelte" Funktion aufgerufen und das Ergebnis ausgewertet werden!

> HINWEIS: Ein Rechner nach diesem Prinzip stellt bezüglich seiner Leistungsfähigkeit die bekannten Windows-Taschenrechner weit in den Schatten!

In welcher Sprache Sie die zu berechnende Formel zusammenbauen ist egal, Voraussetzung ist lediglich das Vorhandensein eines zum Compiler passenden CodeDomProviders.

Im vorliegenden Fall haben wir uns nicht für C#, sondern für VB entschieden, schließlich wollen Sie als C#-Programmierer auch mal einen Blick über den Tellerrand werfen. Viel wichtiger aber ist, dass für den Endnutzer die VB-Syntax einfacher zu verstehen ist, scheitern doch viele bereits an der peniblen Groß-/Kleinschreibung von C#.

> HINWEIS: Ganz abgesehen von seinem Nutzen als universeller Formelrechner bietet dieses Rezept eine eindrucksvolle Demonstration des Prinzips und der Leistungsfähigkeit des Reflection-Mechanismus von .NET.

## Basisversion des Rechners

Das Grundprinzip des Formelrechners soll zunächst an einer auf das Wesentliche beschränkten Variante demonstriert werden.

## Entwurf Bedienoberfläche

Öffnen Sie eine neue Windows Forms-Anwendung und erstellen Sie ein Formular mit folgendem Aussehen:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1484_0.png)

Bei der Gestaltung der Benutzerschnittstelle (Form1) haben Sie viel Spielraum, sodass obige Abbildung lediglich als Vorschlag zu verstehen ist. Wir können sogar auf eine Ergebnis-Schaltfläche verzichten, da wir die Berechnung durch einfaches Betätigen der Enter-Taste starten wollen.

Außerdem gönnen wir uns noch drei weitere TextBoxen, um auch Parameter in die Formel einbauen zu können (es empfiehlt sich, dazu die KeyPreview-Eigenschaft des Formulars auf True zu setzen).

## Die Klasse Calculator

Fügen Sie zum Projekt eine neue Klasse mit dem Namen Calculator hinzu. Die Klasse stellt einzig und allein die statische Methode Calc() bereit, welcher der zu berechnende Ausdruck als String zu übergeben ist. Der Rückgabewert (double) entspricht dem Ergebnis der Berechnung.

Die Calc()-Methode erzeugt den Quellcode für ein gültiges VB-Modul mit einer Klasse, die eine ganz einfache Funktion (ebenfalls mit dem Namen Calc) zur Berechnung dieses Ausdrucks kapselt. Der Code wird kompiliert und ausgeführt. Um den Code dem VB-Compiler zu übergeben, kommt das CodeDOM (Code Document Object Model) zum Einsatz, mit dem sich aus einer Anwendung heraus Programmcode erzeugen lässt. Nach dem Kompilieren werden mittels Reflection auf die erzeugte Assembly zugegriffen und der Ausdruck berechnet.

```
...
using System.CodeDom.Compiler;
using Microsoft.VisualBasic;
using System.Reflection;
namespace CodeDOM
{
static class Calculator
{
```

Zwischenspeichern der Assembly und der Verweise:

```
private static Assembly ass = null;
private static Type aClass = null;
private static MethodInfo aMethod = null;
private static Object obj;
```

Der Berechnungsfunktion wird der Formelausdruck als String übergeben:

```
static public Double Calc(String expr)
{
if (expr.Length == 0) return 0.0;
```

Im Formelausdruck werden die Dezimalkommas durch Dezimalpunkte ersetzt:

```
expr = expr.Replace(',', '.');
```

Compilerparameter definieren:

```
CompilerParameters opt = new CompilerParameters(null, String.Empty, false);
opt.GenerateExecutable = false;
opt.GenerateInMemory = true;
```

Den zu kompilierenden VB-Quellcode müssen wir natürlich noch zeilenweise zusammenbauen, mittendrin findet sich unser zu berechnender Ausdruck. Durch die Anweisung Imports System.-Math können wir mathematische Funktionen wie Sin ... auch ohne vorangestellten Namensraum schreiben. Das Voranstellen von Return kann in den Code eingebaut werden ("in" bewirkt eine neue Zeile, also eine neue VB-Anweisung):

```
String src = "Imports System.Math\n" +
    "Public Class Calculate\n" +
    "Public Function Calc(a) As Double\n" +
    "Return " + expr + "\n" +    // der zu berechnenden Ausdruck!
    "End Function" +
    "End Class\n";
```

Nun kann der VB-Quellcode kompiliert werden:

```
CompilerResults res = new VBCodeProvider().CompileAssemblyFromSource(opt, src);
```

Auf die Fehlerauswertung sollte nicht verzichtet werden:

```
if (res.Errors.Count > 0)
{
    String errors = String.Empty;
    foreach (CompilerError err in res.Errors)
        errors = errors + err.ToString() + "\n";
    ass = null;
    expr = String.Empty;
    throw new ApplicationException(errors);
}
```

Die vom Compiler erzeugte Assembly kann nun ermittelt und mit dem Reflection-Mechanismus ausgewertet werden:

```
ass = res.CompiledAssembly;
```

Die interne Klasse aus der Assembly herausziehen:

```
aClass = ass.GetType("Calculate");
```

Die interne Methode:

```
aMethod = aClass.GetMethod("Calc");
```

Eine Instanz der internen Klasse erzeugen:

```
obj = Activator.CreateInstance(aClass);
```

Die interne Methode aufrufen und das Ergebnis zurück liefern:

```
return Convert.ToDouble(aMethod.Invoke(obj, null));
}
}
}
```

## Quellcode Form1

```
...
namespace CodeDOM
{
    public partial class Form1 : Form
    {
```

Die zentrale Anlaufstelle bei Änderung der Eingabewerte:

```
private void Berechnung()
{
}
```

Den Formelausdruck zuweisen:

```
String str = textBox1.Text.ToUpper();
```

Die Parameter X, Y, Z direkt in den Formelausdruck einbauen:

```
str = str.Replace("X", textBox2.Text).Replace("Y", textBox3.Text).
 Replace("Z", textBox4.Text);
```

Start der Berechnung (eine Instanzierung der Klasse Calculator kann entfallen, da lediglich ein statischer Methodenaufruf erfolgt). Aufgrund der vielen möglichen Compilerfehler bei Syntaxverstößen wird der entscheidende Methodenaufruf in einer Fehlerbehandlung gekapselt:

```
try
{
    double res = Calculator.Calc(str);
    str = res.ToString();
}
```

Um das Dezimaltrennzeichen einheitlich als Punkt darzustellen, wandeln wir im Ergebnisstring das Komma einfach in einen Punkt um:

```
label13.Text = str.Replace(",", ".");
}
catch (Exception ex)
{
    label13.Text = String.Empty;
    MessageBox.Show(ex.Message);
}
}
```

Alle vier TextBoxen verwenden den folgenden gemeinsamen KeyPress-Eventhandler, er sorgt dafür, dass die Berechnung mittels Enter-Taste gestartet wird:

```
private void textBox_KeyPress(object sender, KeyPressEventArgs e)
{
    if (e.KeyChar == (char)Keys.Enter)
    {
        Berechnung();
        e.Handled = true;
    }
}
...
}
