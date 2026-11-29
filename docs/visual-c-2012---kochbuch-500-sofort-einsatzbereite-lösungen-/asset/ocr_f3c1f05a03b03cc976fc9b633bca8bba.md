Der Input-Level ist ein vorzeichenloser Wert. Für die von uns gewählte 8-Bit Abtastgenauigkeit liegt er zwischen 0 und 127 (0x7F), bei 16-Bit Abtastung zwischen 0 und 32.767 (0x7FFF);

```
byte level = byte.Parse(buffer.ToString());
// 0 ... 127
progressBar1.Value = level;
}
```

# Test

Die Aussteuerungsanzeige funktioniert sowohl vor als auch während der Aufnahme.

![](bbox=[0.125, 0.305, 0.465, 0.485])

# R200 Pegeldiagramm aufzeichnen

So richtig professionell wirkt ein Sound Recorder erst dann, wenn man den Pegelverlauf in Echtzeit auf einem Diagramm verfolgen kann. Diese, u.a. auch bei medizinischen Überwachungsgeräten übliche Darstellung wollen wir anhand einer Programmerweiterung des Vorgängerrezepts

+   ▶ R199 Mikrofonpegel anzeigen

demonstrieren.

# Oberfläche

Ergänzen Sie das vorhandene Formular durch eine PaintBox und ein repräsentatives Label. Gestalten Sie die Oberfläche entsprechend der Laufzeitabbildung am Schluss dieses Rezepts.

# Quellcode-Ergänzungen

Um wegen der zahlreichen Ergänzungen die Übersicht nicht zu verlieren, empfiehlt es sich insbesondere bei diesem Rezept, den kompletten Code von den Buchdaten in die Entwicklungsumgebung zu laden und in seiner Gesamtheit zu analysieren.