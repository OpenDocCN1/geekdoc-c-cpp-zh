# Oberfläche

Zum Testen benötigen wir ein Formular mit drei Buttons (damit rufen wir die verschiedenen Versionen der Methode addGuthaben auf). Außerdem brauchen wir ein repräsentatives Label für die Ergebnisanzeige (siehe folgende Laufzeitansicht).

# Quellcode

Um den Code überschaubarer zu machen, wurden die Klassen CKunde und CPrivatKunde gleich innerhalb von Form1 implementiert.

```
public partial class Form1 : Form
{
    ...
    public class CKunde
    {
```

Jeder Kunde hat ein Netto-Guthaben:

```
public decimal guthaben;
```

Die erste Methodenüberladung nimmt als Parameter den Nettobetrag entgegen:

```
public void addGuthaben(decimal netto)
{
    guthaben += netto;
}
```

Die zweite Methodenüberladung benötigt zwei Parameter, den Bruttobetrag und die Mehrwertsteuer:

```
public void addGuthaben(decimal brutto, decimal mwst)
{
    guthaben += brutto / (1 + mwst);
}
```

Die dritte Version der Methode erhöht das Kundenguthaben um 5 Euro, allerdings ist sie als virtual deklariert und kann deshalb (muss aber nicht) in der Nachkommen-Klasse CPrivatKunde überschrieben werden.

```
public virtual void addGuthaben()
{
    guthaben += 5;
}
```

Die Klasse CPrivatKunde erbt von CKunde und überschreibt (override) die Methode addGuthaben:

```
public class CPrivatKunde : CKunde
{
    public override void addGuthaben()
    {
```