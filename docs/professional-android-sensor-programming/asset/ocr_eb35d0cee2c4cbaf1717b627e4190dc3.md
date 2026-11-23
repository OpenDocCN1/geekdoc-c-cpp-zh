# LISTING 17-1 (continued)

```
)
public WordMatcher(List<String> wordsIn)
{
    words = new LinkedHashSet<String>(wordsIn);
}

public Set<String> getWords()
{
    return words;
}

public boolean isIn(String word)
{
    return words.contains(word);
}

public boolean isIn(String [] wordsIn)
{
    boolean wordIn = false;
    for (String word : wordsIn)
    {
        if (isIn(word))
        {
            wordIn = true;
            break;
        }
    }
    return wordIn;
}
```

The code in Listing 17-2 contains a receiveWhatWasHeard() method that creates a WordMatcher and uses it to check against the possible recognitions in heard.

# LISTING 17-2: Using WordMatcher to interpret recognition results for an “add” command

```
protected void receiveWhatWasHeard(List<String> heard,
        float[] confidenceScores)
{
    WordMatcher command = new WordMatcher("add");
    for (String said : heard)
    {
        if (command.isIn(said.split("\\s+")))
        {
            Log.d(TAG, "heard add");
            break;
        }
    }
}
```