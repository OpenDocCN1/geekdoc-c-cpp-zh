# Programmierung

In die Klasse `Form1` tragen Sie zunächst folgenden Code ein, wie er Ihnen bereits in ähnlicher Gestalt aus der entsprechenden Konsolenanwendung bekannt ist:

```
public partial class Form1 : Form
{
    private double[] arr;
    private double max, min;
    private string av;
    // globale Variablen deklarieren

    private void berechne()
    {
        double sum = arr[0];
        min = arr[0]; max = arr[0];
        // lokale Variablen deklarieren und initialisieren
        // globale Variablen initialisieren
        int n = arr.Length - 1;
        for (int i = 1; i <= n; i++)
        {
            if (arr[i] > max)
                max = arr[i];
            else
                if (arr[i] < min) min = arr[i];
            sum += arr[i];
        }
    }
```

Durchschnitt berechnen:

```
double d = sum / (n + 1);
av = d.ToString("#0.00"); // globale Variable zuweisen
}
```

Der folgende Event-Handler für das `KeyUp`-Ereignis von `textBox1` überträgt dann den Eintrag nach `listBox1`, wenn die Enter-Taste gedrückt wird. Anschließend wird der Eintrag in der Textbox gelöscht, um für neue Zahleneingaben bereit zu sein.

> HINWEIS: Tippen Sie den Rahmencode dieser Event-Handler nicht per Hand ein, sondern erzeugen Sie ihn über die `Ereignisse`-Seite des Eigenschaftenfensters (F4)!

![](bbox=[0.11, 0.73, 0.58, 0.93])

Eigenschaften | Projektmappen-Explorer