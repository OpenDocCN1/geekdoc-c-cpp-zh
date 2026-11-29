# Test

Starten Sie das Programm und verschieben Sie einige Dateien per Drag & Drop in das Anwendungsfenster:

![](bbox=[0.112, 0.2, 0.88, 0.58])

# R225 System-Icons verwenden

Möchten Sie System-Icons oder -Bitmaps verwenden, müssen Sie diese nicht unbedingt als Ressourcen in die Anwendung aufnehmen. Sie können sie auch mit Hilfe von DrawIcon direkt aus dem System abrufen. Das spart Speicherplatz.

# Oberfläche

Ein Windows Form und ein Button.

# Quelltext

```
public partial class Form1 : Form
{
    private void button1_Click(object sender, EventArgs e)
    {
        Graphics g = this.CreateGraphics();
    }
```