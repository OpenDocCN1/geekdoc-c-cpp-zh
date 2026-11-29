
## Test

Geben Sie einen beliebig komplizierten bzw. verschachtelten arithmetischen Ausdruck ein (mit oder ohne Parameter x, y, z). Grundlage ist zwar die VB-Syntax, aber die Unterschiede zu C# sind minimal. Die Groß-/Kleinschreibung ist ohne Bedeutung, was hier ein großer Vorteil ist.

Starten Sie die Berechnung mit der Enter-Taste!

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1488_0.png)

Bei syntaktischen Verstößen erfolgen in der Regel recht ausführliche Fehlermeldungen. Das Beispiel in der folgenden Abbildung zeigt die Meldung, wenn versehentlich der VB-Quadratwurzel-Operator SQR mit SQR verwechselt wurde:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1488_1.png)

## Bemerkungen

- Die Klasse Calculator ist ausbaufähig, denn sie kann nicht nur einen einzigen Ausdruck, sondern auch einen kompletten Algorithmus berechnen, in welchem weitere Funktionen aufgerufen werden können. In diesem Fall empfiehlt sich ein mehrzeiliges Textfeld, das in der VB-Code einzugeben ist. Vorher ist auf das Vorhandensein der Return-Anweisung zu prüfen, sodass diese nur im Bedarfsfall (wie in unserem Beispiel) per Programmcode hinzugefügt werden muss.

- Wollen Sie für den zu berechnenden Ausdruck nicht die VB-, sondern die C#-Syntax verwenden, muss natürlich ein anderer Quellcode „zusammengebaut“ werden und Sie müssen den entsprechende C#-Codeprovider instanzieren. Bei der Eingabe der Berechnungsformel wäre dann penibel auf die Groß-/Kleinschreibung zu achten.

## Assembly auf Festplatte speichern

In Erweiterung der Grundversion des Formelrechners möchten wir das Programm so modifizieren, dass eine Assembly nicht nur im Arbeitsspeicher dynamisch erstellt wird, sondern in persistenter Form auf der Festplatte abgelegt und zu einem späteren Zeitpunkt erneut geladen und genutzt werden kann.

## Oberfläche

Erweitern Sie das Formular um zwei zusätzliche Schaltflächen, sowie um einen OpenFileDialog und einen SaveFileDialog:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1489_0.png)

## Quelltext (Form1)

HINWEIS: Wir beschränken uns auf die Änderungen im Programm.

```
...
public partial class Form1 : Form
{
...
Die Assembly als Datei erstellen:
    private void button1_Click(object sender, EventArgs e)
    {
Dateinamen ermitteln:
    if (saveFileDialog1.ShowDialog() == DialogResult.OK)
    {
```

Gleicher Ablauf wie bei der Klasse Calculator:

```
string expr = textBox1.Text.Trim().ToLower();
if (expr.Length == 0) return;
CompilerParameters opt = new CompilerParameters(null, "", false);
opt.GenerateExecutable = false;
```

Doch hier kommt der Unterschied:

```
opt.GenerateInMemory = false;
opt.OutputAssembly = saveFileDialog1.FileName;
String src = "Imports System.Math" +
"Public Class Calculate" +
"Public Function Calc(X As Double, Y As Double, " +
"Z As Double) As Double" +
"Return " + expr + " * ln" + // der zu berechnende Ausdruck!
"End Function" +
"End Class" +
```

Zusätzlich fügen wir eine zweite Funktion in die Assembly ein, über die wir das Funktionsergebnis als String zurückgeliefert bekommen:

```
"Public Function CalcExpression() As String" +
"Return "" * exp + "" * ln" +
"End Function" +
"End Class";
```

Etwas Fehlerbehandlung:

```
CompilerResults res = new VBCodeProvider().CompileAssemblyFromSource(opt, src);
if (res.Errors.Count > 0)
{
    String errors = "";
    foreach (CompilerError cerr in res.Errors)
    {
        errors = errors + cerr.ToString() + "\n";
        MessageBox.Show(errors);
    }
}
```

Ist eine Assembly erstellt, können wir diese zu jedem späteren Zeitpunkt wieder laden:

```
private void button2_Click(object sender, EventArgs e)
{
    if (openFileDialog1.ShowDialog() == DialogResult.OK)
    {
        double x, y, z;
        x = Convert.ToDouble(textBox2.Text);
        y = Convert.ToDouble(textBox3.Text);
        z = Convert.ToDouble(textBox4.Text);
    }
}
```

Typ abrufen:

```
Type typ = Assembly.LoadFrom(openFileDialog1.FileName).GetType("Calculate");
```

```
Instanz erstellen:

object obj = Activator.CreateInstance(typ);
```

```
Die beiden Methoden parametrieren und aufrufen:

MethodInfo meth1 = typ.GetMethod("Calc");
double ret1 = (double)meth1.Invoke(obj, new object[] { x, y, z });
MethodInfo meth2 = typ.GetMethod("CalcExpression");
string ret2 = (string)meth2.Invoke(obj, new object[] {});
```

```
Anzeige der Funktionsergebnisse:

MessageBox.Show("Funktion = " + ret2.ToString());
MessageBox.Show("Ergebnis = " + ret1.ToString());
}
}
}
```

## Test

Geben Sie einen beliebig komplizierten bzw. verschachtelten arithmetischen Ausdruck ein (mit oder ohne Parameter x, y, z) und speichern Sie nach erfolgreichem Test die Assembly ab. Mit dem .NET-Reflector (oder auch ILSpy) können Sie jetzt einen Blick in die neu erstellte Assembly werfen.

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1491_0.png)

Wie nicht anders zu erwarten, finden sich hier beide Methoden, auch der zugehörige Quellcode dürfte Ihnen bekannt vorkommen.

Nach dem Laden der Assembly werden die Werte der drei Textboxen für die Berechnung herangezogen:

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1492_0.png)

## Berechnungsergebnisse als Diagramm darstellen

In der Basisversion des Formelrechners wurde gezeigt, wie man mittels CodeDOM beliebig komplizierte mathematische Formeln auswerten kann. Will man allerdings eine grafische Auswertung (Funktionsdiagramm) vornehmen, so sind in der Regel einige hundert aufeinanderfolgende Aufrufe der Formel bei schrittweise sich ändernden Parametern erforderlich. Damit stößt das bereits gezeigte Verfahren an seine Grenzen, denn das wiederholte Kompilieren und Auswerten würde auch bei einem schnellen Rechner unzumutbar viel Zeit verbrauchen.

> HINWEIS: Da es nicht sinnvoll ist, bei gleichem Formelausdruck und geänderten Variablen die Assembly immer wieder erneut zu kompilieren, speichern wir die entsprechenden Verweise auf die einmal erzeugte Assembly intern (im Arbeitsspeicher) ab und greifen bei Bedarf darauf zu.

Wir wollen die Vorgehensweise anhand einer bescheidenen Grafik für die bekannte Spaltfunktion sin(x)/x erläutern.

## Oberfläche

Das nackte Startformular (Form1), ausgestattet mit einer einzigen TextBox, genügt! Weisen Sie der TextBox die Text-Eigenschaft "sin(x)/x" zu (Leerzeichen und Groß-/Kleinschreibung spielen keine Rolle).

## Die Klasse CalculatorX

Die Änderungen gegenüber der Klasse Calculator sind durch Fettdruck hervorgehoben:

```
...
using System.CodeDom.Compiler;
using Microsoft.VisualBasic;
using System.Reflection;
...
static class CalculatorX
{
    private static Assembly ass = null;
    private static Type aClass = null;
    private static MethodInfo aMethod = null;
    private static String expression = String.Empty;
    private static Object obj = null;

    static public Double Calc(String expr, double x)
    {
        if (expr.Length == 0) return 0.0;

        if (expr != expression)    // expr hat sich geändert
        {
            expression = expr;
            CompilerParameters opt = new CompilerParameters(null, String.Empty, false);
            opt.GenerateExecutable = false;
            opt.GenerateInMemory = true;

            String src = "Imports System.Math" +
                "Public Class Calculate" +
                "Public Function Calc(x As Double) As Double" +
                "Return " + expr + "" +
                "End Function" +
                "End Class";

            CompilerResults res = new VBCodeProvider().CompileAssemblyFromSource(opt, src);
            if (res.Errors.Count > 0)
            {
                String errors = String.Empty;
                foreach (CompilerError err in res.Errors)
                {
                    errors = errors + err.ToString() + "";
                }
                ass = null;
                expression = String.Empty;
                throw new ApplicationException(errors);
            }
            ass = res.CompiledAssembly;
            aClass = ass.GetType("Calculate");
            aMethod = aClass.GetMethod("Calc");
            obj = Activator.CreateInstance(aClass);
        }
    }
}
```
