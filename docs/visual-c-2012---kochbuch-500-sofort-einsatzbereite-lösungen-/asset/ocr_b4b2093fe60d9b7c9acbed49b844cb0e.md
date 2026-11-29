# Test

Endlich ist es geschafft, und das ungleiche Rennen kann beginnen:

![](bbox=[0.12, 0.18, 0.88, 0.51])

# R275 Ereignisse programmieren

Da wir uns bis jetzt ausgiebig nur mit Eigenschaften und Methoden von Objekten beschäftigt haben, wollen wir auch die Dritten im Bunde – die Ereignisse – nicht vergessen. Ein Ereignis wird innerhalb einer Klasse definiert und ausgelöst und von einer anderen Klasse mit einer Ereignisbehandlungsmethode (Eventhandler) ausgewertet.

Wir wollen die Programmierung anhand eines Ereignisses ELichtHufe erklären, welches wir zur Klasse CAuto hinzufügen.

# Ergänzungen zur Klasse CAuto

```
public class CAuto
{
```

Grundlage einer jeden Ereignisdefinition ist ein Delegate (also ein Methodentyp), der den Typ des Eventhandlers beschreibt:

```
public delegate void LichtHufe(object sender);
```