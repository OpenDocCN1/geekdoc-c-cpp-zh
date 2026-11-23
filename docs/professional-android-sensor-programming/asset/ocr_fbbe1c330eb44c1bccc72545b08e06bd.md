# LISTING 17-8 (continued)

```
```java
private FtsIndexedFoodDatabase(Context context)
{
    databaseHelper = new DatabaseHelper(context.getApplicationContext());
    database = databaseHelper.getWritableDatabase();
}

public static synchronized FtsIndexedFoodDatabase getInstance(
        Context context)
{
    if (instance == null)
    {
        instance =
                new FtsIndexedFoodDatabase(context.getApplicationContext());
    }

    return instance;
}

public List<MatchedFood> retrieveBestMatch(String input)
{
    return retrieveBestMatch(input, false, false, false);
}

/**
 * return a list of best matching Foods ordered by best match
 */
public List<MatchedFood> retrieveBestMatch(String input, boolean prefix,
        boolean or, boolean phrase)
{
    final String[] columns = {
            ( COLUMN_FOOD, COLUMN_CALORIE, "*offsets(foodlist) as offsets *");

    // sort the food by a score
    TreeMap<Integer, List<MatchedFood>> scoredMatches =
            new TreeMap<Integer, List<MatchedFood>>();

    input = input.trim();
    // handle different types
    if (prefix)
    {
        // add start at end of the input words
        input = input.replaceAll("\\s+", " * ");
        input = input + " *";
    }
    if (or)
    {
        input = input.replaceAll("\\s+", " * OR ");
    }
    if (phrase)
    {
        input = "\"" + input + "\"";
    }
    Log.d(TAG, "query: " + input);
```
```