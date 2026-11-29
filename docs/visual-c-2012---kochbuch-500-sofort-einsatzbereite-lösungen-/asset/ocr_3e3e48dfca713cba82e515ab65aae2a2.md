Die weiteren Schritte hängen dann davon ab, welche Dialoge Sie in das Setup mit eingeschlossen haben.

> HINWEIS: Für ein wirklich sinnvolles Setup-Programm werden Sie nicht um den Erwerb der Vollversion von InstallShield herumkommen – in der Limited Edition sind einfach zu viele Optionen gesperrt.

# R269 Eine farbige Konsolenanwendung realisieren

"Totgesagte leben länger!" und so überrascht die Console-Klasse mit einer Vielzahl farbiger Features. Das vorliegende Rezept soll dazu einen kleinen Eindruck vermitteln.

Öffnen Sie ein neues Projekt vom Typ "Konsolenanwendung".

# Quellcode

```
class Program
[

Die folgende Methode zeichnet einen "Truck" in der Farbe cc am linken Rand der Zeile y:
    static void DrawTruck(ConsoleColor cc, int y)
    {

    Karosserie zeichnen:
        Console.BackgroundColor = cc;
        Console.CursorTop = y;
        Console.CursorLeft = 5; Console.Write(" ");
        Console.CursorLeft = 6; Console.Write(" ");
        Console.CursorTop = y+1;
        for (int i = 1; i < 9; i++)
        {
            Console.CursorLeft = i; Console.Write("");
        }

    Räder zeichnen:
        Console.BackgroundColor = ConsoleColor.Black;
        Console.ForegroundColor = cc;
        Console.CursorTop = y+2;
        Console.CursorLeft = 2; Console.Write("0");
        Console.CursorLeft = 7; Console.Write("0");
    }
```