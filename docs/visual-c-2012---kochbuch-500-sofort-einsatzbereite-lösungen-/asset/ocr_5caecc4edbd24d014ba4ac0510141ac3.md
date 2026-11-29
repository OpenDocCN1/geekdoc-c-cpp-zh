![](bbox=[0.12, 0.11, 0.88, 0.45])

# ## Quellcode

Ändern Sie den Klassenbezeichner Form1 in Form2 und speichern Sie die Änderung:

```
static class program
{
    [STAThread]
    static void Main()
    {
        ...
        Application.Run(new Form2());
    }
}
```

# ## Test

Wenn Sie jetzt das Programm kompilieren und erneut starten, erscheint Form2 und nicht Form1.

+   R65 Das Schließen des Formulars verhindern

+   R66 Mit mehreren Formularen arbeiten

zeigen, wie Sie vom Startformular aus andere Formulare aufrufen.