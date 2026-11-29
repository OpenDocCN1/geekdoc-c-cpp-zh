Eine zweite API-Funktion, mit deren Hilfe wir den Titeltext des Fensters ermitteln:

```
[DllImport("user32")]
public static extern int GetWindowText(Int hWnd, StringBuilder lpString,
uint bufferSize);
```

Ein Hilfsarray, das wir in der Callback-Routine mit den Fenster-Handles füllen:

```
ArrayList windowHandles = new ArrayList();
```

Die eigentliche Callback-Routine:

```
private bool MyCallback(Int hWnd, Int lParam)
{
windowHandles.Add(hWnd); return true;
}
```

Mit dem Laden des Formulars starten wir zunächst die Callbackroutine über EnumWindows

```
private void Form1_Load(object sender, EventArgs e)
{
EnumWindows(new EnumWindowsCallback(MyCallback), 0);
}
```

... bevor wir die ArrayList auswerten:

```
foreach (int i in windowHandles)
{
StringBuilder name = new StringBuilder(255);
GetWindowText(i, name, 255);
listBox2.Items.Add(i.ToString() + " : " + name);
}
}
```

# Test

Nach dem Start werden Ihnen die Informationen in den ListBoxen angezeigt:

![](bbox=[0.12, 0.695, 0.73, 0.925])