```
private bool printPage(Graphics g, Rectangle printRec, string[] txtlines,
    Font fnt, int lMax, int pMr)
{
Druckposition auf linke obere Ecke setzen:
    float x = printRec.X;
    float y = printRec.Y;
Zeilenhöhe ermitteln:
    float lineH = g.MeasureString("X", fnt).Height;
Seitennummer drucken:
    g.DrawString("Seite " + pMr.ToString(), fnt, Brushes.Black, x+printRec.Width - 100, y);
    y += 2 * lineH;
Das Layoutformat festlegen (die NoWrap-Option deaktiviert den Textumbruch während des Formatierens):
    StringFormat sf = new StringFormat(StringFormatFlags.NoWrap);
Alle Zeilen durchlaufen:
    for (int i;
        for (i = lMax + (pMr - 1); i < lMax + pMr; i++)
    {
        RectangleF rectf = new RectangleF(x, y, printRec.Width, lineH);
        if (i < txtlines.Length)
        {
Die Zeile drucken:
    g.DrawString(richTextBox1.Lines[i], fnt, Brushes.Black, rectf, sf);
    y += 1lineH;
    }
}
Der Rückgabewert der Funktion ist false, sobald die letzte Zeile der Seite gedruckt ist:
    if (i > txtlines.Length - 1) return false;
    else return true;
}
```

# # Test

Laden Sie ein Dokument und überzeugen Sie sich zunächst in der Druckvorschau, ob alles wie geplant funktioniert: