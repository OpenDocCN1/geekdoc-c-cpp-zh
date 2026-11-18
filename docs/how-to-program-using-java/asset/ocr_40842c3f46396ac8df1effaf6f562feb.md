```
|| word.charAt (i) == 'u' {
    vowels ++;
}
else {
    consonants ++;
}
}
```

```
public void printResults ()
{
    System.out.println ("\"" + word + "\" contains ");
    if (vowels ==1) {
        System.out.print ("1 vowel and ");
    }
    else {
        System.out.print (vowels + " vowels and ");
    }
    if (consonants ==1)
        System.out.println ("1 consonant");
    }
    else {
        System.out.println (consonants + " consonants");
    }
}
```

```
public static void main (String args[])
{
    WordStats ws = new WordStats ();
    // get word
    System.out.print ("Enter word: ");
    ws.setWord (Console.readString ());
    // analyse
    ws.count ();
    // output results
    ws.printResults ();
}
```

# What would the dry run reveal? What is the error?

There is nothing obviously wrong with this program. Running it would reveal that the results are always wrong. You might want to get hold of the program from the web site and try it out. Remember that it doesn't work!

Examples of its output are:

```
Enter word: bluej
'bluej' contains 2 vowels and 2 consonants
```

```
Enter word: elvis
'elvis' contains 2 vowels and 2 consonants
```