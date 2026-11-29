Und schließlich der START/STOPP-Button:

```
private void button1_Click(object sender, EventArgs e)
{
    if (button1.Text == "START") // auf START geklickt
    {
    }
```

Die Aufnahme beginnt:

```
string mciStr = "record myAlias";
int res = mciSendString(mciString, null, 0, IntPtr.Zero);
if (res != 0)
{
    MessageBox.Show(getMciError(res),
    "MCI-Fehler beim Starten der Aufnahme ("Record-Befehl")",
    MessageBoxButtons.OK, MessageBoxIcon.Error);
    button1.Text = "STOPP";
}
else // auf STOPP geklickt
{
}
```

Die Sound-Datei wird im aktuellen Verzeichnis abgespeichert:

```
string mciStr = "save myAlias " + shortPathName() + "\\Test.wav";
int res = mciSendString(mciStr, null, 0, IntPtr.Zero);
if (res != 0)
{
    MessageBox.Show(getMciError(res),
    "MCI-Fehler beim Speichern der Datei ('Save'-Befehl)",
    MessageBoxButtons.OK, MessageBoxIcon.Error);
    button1.Text = "START";
}
}
}
```

# Test

Vergewissern Sie sich, dass an Ihren PC ein Mikrofon angeschlossen ist und dass es korrekt funktioniert (siehe Bemerkungen).

Nach Klick auf die START-Schaltfläche ändert sich deren Beschriftung in STOPP und die Aufnahme beginnt. Jetzt können Sie zum Beispiel eine Probe Ihrer Gesangskünste abliefern. Nach Aufnahmestopp findet sich die Sounddatei Test.wav im aktuellen Projektverzeichnis (bzw. im ...\\bin\\Debug-Unterverzeichnis Ihres Projektordners).

Nach Doppelklick auf die Sounddatei dürfte sich normalerweise der Windows Media Player öffnen und Sie können sich das Ergebnis Ihrer gesanglichen Darbietungen anhören, oder aber Sie verwenden zur Wiedergabe das Rezept

+   ▶ R201 Sound-und Video-Dateien per MCI abspielen