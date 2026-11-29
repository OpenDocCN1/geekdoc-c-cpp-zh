```
protected override void WndProc(ref Message m)
{
    ...
    base.WndProc(ref m);
}
```

Die eigentliche Umsetzung ist relativ einfach, mit einer switch- oder if-Anweisung können Sie, in Abhängigkeit von den übergebenen Botschaften, weitere Methoden ausführen. Die ursprüngliche Prozedur sollten Sie jedoch in jedem Fall weiterhin aufrufen (base.WndProc), andernfalls könnte es schnell zu Problemen kommen.

> **HINWEIS:** Sie können auch neue Messages erzeugen und diese an die Basis-Methode übergeben. So lassen sich Filter erzeugen oder Werte ändern.

Ein kleines Beispielprogramm demonstriert Ihnen die Möglichkeiten von WndProc, das Programm verhindert das Herunterfahren des Systems¹.

# Oberfläche

Lediglich ein Windows Form ist erforderlich.

# Quelltext

```
public partial class Form1 : Form
{
}
```

Wir müssen die Botschaft definieren (siehe Win32-API-Hilfe):

```
const int WM_QUERYENDSESSION = 0x8011;
bool Shutdown = false;
```

Auswerten der Botschaft:

```
protected override void WndProc(ref Message m)
{
```

Es handelt sich um die betreffende Botschaft:

```
if (m.Msg == WM_QUERYENDSESSION)
{
    Shutdown = true;
}
base.WndProc(ref m);
}
```

Das Formular wird von Windows zum Schließen aufgefordert, bei einem Shutdown verhindern wir dieses: