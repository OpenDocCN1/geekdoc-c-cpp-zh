
## LISTING 17-7: Creating a virtual FTS table

```java
private static final String TABLE_FOOD = "foodlist";
public static final String COLUMN_FOOD = "food";
public static final String COLUMN_CALORIE = "calorie";

public void createTables(SQLiteDatabase db)
{
    db.execSQL("CREATE VIRTUAL TABLE " +
            TABLE_FOOD + " USING fts3(tokenize=porter," +
            COLUMN_FOOD + " TEXT, " +
            COLUMN_CALORIE + " REAL);");
}
```

Once your app has created the database, it can utilize the various FTS commands in addition to the normal SQLite queries. The examples in this discussion assume there is a food database with the following data:

- * Red Concord Grapes
- * red grape
- * grape leaves
- * orangegrapefruit juice
- * Grapes
- * Grape
- * Grapefruit
- * Red Grapefruit

## Using the LIKE Operator

Before explaining how FTS works, it is useful to understand the alternative, using normal SQLite and its LIKE operator. In SQLite you can use LIKE to make pattern-matching comparisons between strings and a pattern. The pattern consists of text and two possible operators. If you include the percent symbol (%), SQLite matches text plus zero or more characters in the string. If you include an underscore (_), it matches any single character in the string.

For example, query Q1 matches any item that starts with "grape," namely grape leaves, Grapes, Grape, and Grapefruit:

```
Q1: SELECT * from Food WHERE food LIKE 'grape%';
```

Query Q2 matches all the data because grape is part of all the strings:

```
Q2: SELECT * from Food WHERE food LIKE '%grape%';
```

The problem with the LIKE operator is that it performs a string comparison between the pattern and the whole text within each database field instead of comparing the pattern with each whole word. This can result in matching strings within words such as matching the grape pattern with Grapefruit. Such matches are not helpful for matching with users’ utterances. Another weakness of the LIKE operator is that it returns results in no particular order.

## Using the FTS MATCH Operator

FTS executes a text search query to find matching rows in the database. It matches on individual, whole search terms. Additionally, FTS has other functions that return information you can use to rank results from a search query.

Query Q1 could be written in FTS as the prefix query Q3 with slightly different results:

```
Q3: SELECT * FROM Food WHERE food MATCH 'grape*'
```

Instead of LIKE, FTS uses MATCH. Query Q3 matches everything except orangegrapefruit juice because all other rows contain a word that starts with grape. You can make several variations to your MATCH expression to change how strict it is at matching. Some possible variations are as follows:

- Term query: Without adding any additional syntax, a query might look like Q4:

```
Q4: SELECT * FROM Food WHERE food MATCH 'red grape'
```

Q4 searches for text fields that have the words “red” and “grape” in it. Therefore, it matches red grape and Red Concord Grapes, but not Red Grapefruit.

- Phrase query: Phrase queries allow the query to match multiple words in a row with no words in between. To specify a phrase query you surround the phrase you want to match with quotes.

Phrase queries are stricter than term queries. If the user happens to add a word within a command like “red uh grape,” FTS will be unable to match with “red grape.”

Q5 matches red grape, but not Red Grapefruit nor Red Concord Grapes:

```
Q5: SELECT * FROM Food WHERE food MATCH 'red grape'
```

- Prefix query: Prefix queries match strings with variable endings. If you add an asterisk (*) at the end of your pattern, FTS matches any token that has the initial characters before the *. For example, query Q6 matches red grape, Red Grapefruit, and Red Concord Grapes. It matches Red Grapefruit because the grape* pattern indicates that as long as the string starts with grape, match it. It doesn’t match grape leaves because it doesn’t contain a word that starts with red:

Q6: SELECT * FROM Food WHERE food MATCH 'red* grape*'

- Restrict column: Instead of searching all columns, you can search for specific columns in your database by specifying “column:” before each of the search terms. For example, Q7 searches only the food column:

Q7: SELECT * FROM Food WHERE food MATCH 'food:grape'

- OR operator: Normally match uses the AND operator between tokens. If you use OR instead the query can return partial matches. Partial matches could be useful for making a best guess at what the user said. Query Q8 returns Red Concord Grapes, red grape, grape leaves, Grapes, Grape, and Red Grapefruit. It doesn’t match orangegrapefruit juice because the matches must contain red or grape. It matches the other words because they contain either red or grape.

```
Q8: SELECT * from Food WHERE food MATCH 'red OR grape'
```

Additionally, as the queries this section describes show, FTS queries are case-insensitive. The only way to change this is to change the tokenizer that FTS uses. However, the tokenizers available by default in Android’s SQLite are both case-insensitive. Therefore, to create a case-sensitive FTS tokenizer you either need to somehow modify the default Android SQLite to add a new tokenizer, written in C, or use your own SQLite version.

## Implementing FTS

To implement FTS for speech recognition, your app needs two pieces of code. First, it needs code to query the main SQLite database. Second, it needs code to match query results with a user’s utterances.

Listing 17-8 shows the FtsIndexedFoodDatabase class. It has all the code to create, access, and query the database. For querying, the class contains the retrieveBestMatch() method:

```
public List<Food> retrieveBestMatch(String input,
boolean prefix, boolean or,
boolean phrase)
```

retrieveBestMatch() allows an app to specify the different types of queries described earlier. The method creates a query with input text. Then, the method modifies the query in various ways to add query operators according to the method parameters. For example, if you set the or parameter to true, the method turns the query from an AND query into an OR query by adding the OR operator between each input word.

In addition to allowing an app to specify a query, retrieveBestMatch() also ranks the query results so that the best match appears first. To do this, the method requests a special FTS return value called offsets for each query. The information in offsets allows the code to determine which terms in the query were matched. retrieveBestMatch() uses the number of matched terms to rank the results.

## LISTING 17-8: Queries an FTS indexed food database.

```java
public class FtsIndexedFoodDatabase
{
private static final String TAG = "FtsIndexedFoodDatabase";
private static final int DATABASE_VERSION = 1;
private static final String DATABASE_NAME = "FoodDatabaseFts";
private static final String TABLE_FOOD = "foodlist";

public static final String COLUMN_FOOD = "food";
public static final String COLUMN_CALORIE = "calorie";

private static FtsIndexedFoodDatabase instance;

private DatabaseHelper databaseHelper;
private SQLiteDatabase database;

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
            COLUMN_FOOD, COLUMN_CALORIE, "*offsets(foodlist) as offsets *";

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
}
```
