# Bemerkungen

+   - Die Hexzahlen können Sie in Groß- oder Kleinbuchstaben eingeben. Ausgegeben werden aber nur Großbuchstaben.
+   - Für die Byte-Eingabe verwenden Sie das "Dezimal"-Feld. Es sind nur Ganzzahlen zulässig!
+   - Wie Sie sehen, haben wir für die Anzeige von KByte, MByte und GByte je drei Nachkommastellen vorgesehen. Das können Sie durch Anpassen des Formatierungsstrings ändern.
+   - Verwechseln Sie nicht Dezimalpunkt mit Dezimalkomma (der Unterschied ist bei manchen Schrifttypen und -größen nur schwer zu erkennen).

# R260 Einen langen Hex-String in Bytes umwandeln

Im Zusammenhang mit Verschlüsselungsalgorithmen hat man es gelegentlich mit Strings zu tun, bei denen jeweils zwei Zeichen eine Hexzahl darstellen, z.B.:

```
B0CF85637BFF490ED3A5
```

Jede Hexzahl soll in ein Byte gewandelt werden, also B0 in 176, CF in 207 usw.

Eine einfache Lösung zeigt der folgende Code:

```
string str = "B0CF85637BFF490ED3A5";
for (int i = 0; i < str.Length; i += 2)
{
    string s2 = str.Substring(i, 2);
    byte b = byte.Parse(s2, System.Globalization.NumberStyles.HexNumber);
    Console.WriteLine(s2 + " => " + b.ToString());
}
```

Die Parse-Methode von byte erwartet hier als ersten Parameter einen Hex-String, der zweite Parameter legt fest, dass es sich um die Konvertierung eines Hex-Strings handelt.

Diese einfache Lösung produziert Fehler, wenn der String eine ungerade Zeichenanzahl enthält oder es sich nicht um die Stringdarstellung einer Hexzahl handelt.

Das im Folgenden vorgestellte Demoprogramm verbessert obigen Code, indem es (unter Verwendung von TryParse anstatt Parse) mit entsprechenden Fehlermeldungen reagiert.

# Oberfläche

Ein Formular mit einer TextBox, einer ListBox und zwei Buttons.