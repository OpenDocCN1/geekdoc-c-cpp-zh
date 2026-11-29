| | \multicolumn{2}{c}{weißes Feld} | \multicolumn{2}{c}{schwarzes Feld} |
|---|---|---|---|---|
| | **Index** | **Grafik** | **Index** | **Grafik** |
| schwarze Dame | 20 | ♕ | 21 | ♕ |
| weißer König | 22 | ♔ | 23 | ♔ |
| schwarzer König | 24 | ♔ | 25 | ♔ |

# Quellcode 1 (Grundfunktionen)

```
public partial class Form1 : Form
{
    ...
}
```

Unser Schachbrett ist eine zweidimensionale Matrix aus Label-Controls:

```
private Label[,] Board = null;
```

Die folgenden Konstanten können Sie nach eigenen Wünschen variieren:

```
private const int x0 = 60; // x-Koordinate der linken oberen Ecke
private const int y0 = 20; // y- " " " " "
private const int a = 64; // Kantenlänge eines Felds
```

Im Konstruktor von _Form1_ fügen wir den Code zur Initialisierung unseres Schachbretts mit 8x8 = 64 Feldern hinzu:

```
public Form1()
{
    InitializeComponent();
    Board = new Label[8, 8];
}
```

Eine Zählvariable für die Nummer des aktuellen Zugs:

```
private int nr = 0;
```

Die folgende Methode erzeugt das mit allen Figuren besetzte Schachbrett:

```
public void createChessTable(int x0, int y0, int a)
{
    Label lb = null;
    ...
```

Alle Zeilen durchlaufen:

```
for (int z = 0; z < 7; z++)
{
    ...
```