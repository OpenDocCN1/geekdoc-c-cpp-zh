```
Testing
Wert von i = 10
Wert von i = 9
Wert von i = 8
Wert von i = 7
Wert von i = 6
Wert von i = 5
Wert von i = 4
Wert von i = 3
Wert von i = 2
Wert von i = 1
Wert von i = 0
```

Nanu, da stimmt doch etwas nicht! Die Lösung für dieses "Durcheinander": Da der Anzeige-Task nicht synchron mit dem Arbeits-Task läuft, ist auch der Zugriff auf die Schleifenvariable i nicht "threadsicher", die Anzeige erfolgt mal mit dem alten und mal mit dem neuen Schleifenwert, je nach Laufzeitdauer des Anzeige-Tasks. Beachten Sie dieses bei Verwendung der o.g. Lösung in Ihren Programmen. Eventuell müssen Sie sogar ihren Anzeige-Task mit Wait entsprechend synchronisieren.

```
Task.Factory.StartNew(() =>
{
    for (int i = 0; i < 10; i++)
    {
        Thread.Sleep(1000); // etwas Aktivität simulieren
        var t = Task.Factory.StartNew(() =>
        {
            listBox1.Items.Insert(0, "Wert von i = " + i.ToString());
        },
        token, TaskCreationOptions.None, uiScheduler);
        t.Wait();
    }
Jetzt wartet der Arbeits-Thread auf den Anzeige-Thread!
}).ContinueWith(t =>
...
```

Wie Sie sehen lösen wir hier Probleme, die wir ohne Threading-Programmierung gar nicht hätten¹.

# Bemerkung

Alternativ bietet sich in vielen Fällen die Verwendung von async und await an, dies insbesondere bei Nutzeraktionen, die über Schaltflächen ausgelöst werden. Vor allem aber entfällt in diesem Fall der Wechsel in den Vordergrund-Thread, was uns viel Arbeit und Ärger erspart.

Siehe dazu auch

+   ▶ R128 Collections in Hintergrundthreads füllen