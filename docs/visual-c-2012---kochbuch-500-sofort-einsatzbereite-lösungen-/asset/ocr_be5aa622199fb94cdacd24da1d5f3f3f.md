# Häufigkeit des Vorkommens eines bestimmten Wortes ermitteln:

```
private int getCountForWord(string[] words, string term)
{
    var findWord = from word in words
                   where word.ToLower().Contains(term.ToLower())
                   select word;
    return findWord.Count();
}
```

Start:

```
private void button1_Click(object sender, EventArgs e)
{

```

Das Vorwort unseres Buchs "Visual C# 2012 Grundlagen und Profiwissen" von der Homepage der Autoren laden:

```
string[] words = createWordArray(@"http://www.doko-buch.de/VorwortCS2012.txt");
```

Drei Aktionen parallel ausführen (als Delegaten für den Aufruf der Methoden werden Lambda-Ausdrücke verwendet):

```
Parallel.Invoke(
```

Erste Aktion starten:

```
() =>
{
    longestWord = getLongestWord(words);
},
```

Zweite Aktion starten:

```
() =>
{
    mostCommonWords = getMostCommonWords(words);
},
```

Dritte Aktion starten:

```
() =>
{
    countForWord = getCountForWord(words, "Buch");
}
```

Parallele Ausführung beenden:

```
);
```

Alle Suchergebnisse anzeigen:

```
textBox1.Text = "Erste Aktion:" + Environment.Newline;
textBox1.Text += "Die 10 häufigsten Wörter ab 8 Zeichen: " + Environment.Newline;
textBox1.Text += mostCommonWords + Environment.Newline;
textBox1.Text += "Zweite Aktion:" + Environment.Newline;
```