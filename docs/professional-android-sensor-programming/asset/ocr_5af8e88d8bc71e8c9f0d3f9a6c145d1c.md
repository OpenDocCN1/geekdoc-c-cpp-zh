in that it is resistant to inserted words and the order in which they come. These benefits could mean easy input for the user.

# Considering Ordering

The previous section showed implementations of multi-part commands that did not require the app to consider order. The approach ignores the potential for collisions and makes assumptions that could lead to some failed recognitions. This section explores several approaches for considering order. The approaches require some processing and more constraint on user input.

Matching multi-part commands considering ordering requires your app to introduce a new object, WordList. The source for WordList is in Listing 17-17. WordList splits the string into tokens and then getStringAfter() allows the matching methods to retrieve strings after a certain index in the source string. getStringWithout() allows code to retrieve versions of the string without certain words.

# LISTING 17-17: Extracts parts of an utterance by position

```
public class WordList
{
    private String [] words;

    private String source;

    public WordList(String source)
    {
        this.source = source;
        words = source.split("\\s*");
    }

    public String getStringAfter(int wordIndex)
    {
        int startAt = wordIndex + 1;
        if (startAt >= words.length)
            return "";

    StringBuilder sb = new StringBuilder();
    for (int i = startAt; i < words.length; i++)
    {
        sb.append(words[i]).append(" ");
    }
    return sb.toString();
    }

    public String getStringWithout(int indexToRemove)
    {
        if (indexToRemove >= words.length)
        {
            return "";
```