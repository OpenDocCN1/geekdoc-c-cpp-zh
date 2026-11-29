# Quelltext

```
using System.Runtime.InteropServices;
...
public partial class Form1 : Form
{

```

Die notwendigen API-Funktionen:

```
[DllImport("user32.dll")]
public static extern int ShowWindow( int hWnd, int nFlags);
[DllImport("user32.dll")]
public static extern int FindWindow(string lpClassName, string lpWindowName);
```

Zwei API-Konstanten:

```
public const int SW_HIDE = 0;
private const int SW_SHOW = 1;
```

Ausblenden:

```
private void button1_Click(object sender, EventArgs e)
{
    ShowWindow(FindWindow("Progman", "Program Manager"), SW_HIDE);
}
```

Einblenden:

```
private void button2_Click(object sender, EventArgs e)
{
    ShowWindow(FindWindow("Progman", "Program Manager"), SW_SHOW);
}
```

# Test

Nach Start des Programms und Klick auf den ersten Button werden Sie entgeistert vor einem absoluten leeren Desktop sitzen. Vielleicht auch der richtige Aprilscherz für den Kollegen Besserwisser?

# R227 Die Taskbar ausblenden

Mitunter stört die Taskbar bei der Ausführung einiger Programme. Das vorliegende Rezept zeigt, wie man sie aus einem Programm heraus aus- und wieder einschalten kann.

# Oberfläche

Auf dem Startformular platzieren Sie zwei Buttons, die das Ein- und Ausschalten übernehmen.