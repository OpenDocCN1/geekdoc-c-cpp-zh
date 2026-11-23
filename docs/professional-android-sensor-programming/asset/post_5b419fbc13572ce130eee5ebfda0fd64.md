
## LISTING 17-10 (continued)

```
}
assertTrue(searcher.findMatching("Apple").size() > 0);
assertTrue("stem", searcher.findMatching("Apples").size() > 0);
assertTrue("sounds like", searcher.findMatching("Appeal").size() > 0);
assertFalse("not close enough",
    searcher.findMatching("peel").size() > 0);
}
```

First, the test code creates a FoodIndexBuilder. FoodIndexBuilder allows for several options. You change the path to store the index on disk. If you pass a value of true for the overwrite parameter, the class overwrites the existing index; otherwise, if the index already exists, FoodIndexBuilder does nothing. If you pass null, FoodIndexBuilder uses an in-memory index.

Once created, the code adds some Food objects to the index. Behind the scenes, FoodIndexBuilder uses FoodDocumentTranslator to translate the Food objects to Lucene Documents. FoodIndexBuilder uses a class called RecognitionIndexer to preprocess any text and optionally performs the two indexing strategies discussed earlier, stemming and phonetic indexing. When complete, the test calls get to commit all changes and create a FoodIndexSearcher.

FoodIndexSearcher contains methods to search the index for Food objects. To initialize, FoodIndexSearcher uses methods in LuceneSearcher to load the previously built indexes from whichever Lucene Directory FoodIndexBuilder used. From there, the test can execute some searches.

## LISTING 17-11: Builds a Food index

```
public class FoodIndexBuilder
{
    private static final String TAG = "FoodIndexBuilder";
    private LuceneIndexBuilder builder;
    private Analyzer analyzer;
    public FoodIndexBuilder(boolean phonetic, boolean doStem)
    {
        analyzer = new RecognitionIndexer(phonetic, doStem);
        builder =
            new LuceneIndexBuilder(new RecognitionIndexer(phonetic, doStem));
    }
    public FoodIndexBuilder(String outputDir, boolean overwrite,
        boolean phonetic, boolean doStem)
    {
        analyzer = new RecognitionIndexer(phonetic, doStem);
        builder =
            new LuceneIndexBuilder(outputDir, overwrite,
                new RecognitionIndexer(phonetic, doStem));
    }

    public void addFood(String name, float calories)
    {
        Document doc =
            FoodDocumentTranslator.toDocument(new Food(name, calories));
        builder.addDocument(doc);
        Log.d(TAG, "added: " + doc);
    }

    public FoodSearcher get() throws IOException
    {
        builder.doneWriting();
        return new FoodSearcher(builder.getDirectory(), analyzer);
    }
}
```

## LISTING 17-12: Searches a previously built Food index

```
public class FoodSearcher
{
    private static final String TAG = "FoodSearcher";
    private static final int MAX_NUM_RESULTS = 10000;
    private LuceneIndexSearcher searcher;
    private Analyzer analyzer;

    public FoodSearcher(Directory dir, Analyzer analyzer) throws IOException
    {
        // load the index
        searcher = new LuceneIndexSearcher(dir);
        this.analyzer = analyzer;
    }

    /**
     * if any documents match return true
     */
    public boolean matches(String target)
    {
        return findMatching(target).size() > 0;
    }

    public List<Food> findMatching(String target)
    {
        try
        {
            //Note: this creates a query using the Lucene query syntax
            //by default it OR's all terms in the query
            QueryParser parser =
                new QueryParser(LuceneParameters.VERSION,
                FoodDocumentTranslator.FOOD_NAME, analyzer);
            Query query = parser.parse(target);
            return executeQuery(query);
        }
        catch (ParseException e)
        {
            Log.e(TAG, "error", e);
            return new ArrayList<Food>();
        }
    }

    private List<Food> executeQuery(Query query)
    {
        Log.d(TAG, "searching...");

        List<Food> result = new ArrayList<Food>();

        TopDocs rs = null;
        try
        {
            Log.d(TAG, "query: " + query);
            rs = searcher.getSearcher().search(query, null, MAX_NUM_RESULTS);
            Log.d(TAG, "Found this many documents: " + rs.totalHits);
        }
        catch (IOException e)
        {
            Log.e(TAG, "failed to search", e);
            return result;
        }

        // retrieve search docs
        List<Document> docs = searcher.getDocs(rs, searcher.getSearcher());

        // convert to food objects
        for (Document document : docs)
        {
            result.add(FoodDocumentTranslator.getFood(document));
        }

        return result;
    }
}
```

Once an app has created a Lucene index, it needs to use it to match a user's utterances. Listing 17-13 shows the necessary code to implement a food lookup query using Lucene.

## LISTING 17-13: Uses Lucene index to match a food query

```
protected void receiveWhatWasHeardLuceneFood(List<String> heard,
        float[] confidenceScores)
{
    // create the food index only once
    if (luceneSearcher == null)
    {
        // don't overwrite, but do stemming
        FoodIndexBuilder builder =
                new FoodIndexBuilder(getExternalFilesDir("foodindex")
                        .getAbsolutePath(), false, false, true);
        try {
            // read the foods file and add foods to the builder
            loadLuceneIndex(builder);
        } catch (IOException e) {
            Log.e(TAG, "unable to load index", e);
        }
        try {
            luceneSearcher = builder.get();
        } catch (IOException e) {
            Log.e(TAG, "error", e);
        }
    }
    for (String said : heard) {
        if (luceneSearcher.findMatching(said).size() > 0) {
            Log.d(TAG, "heard a food!");
            break;
        }
    }
}
```

## TRY THIS

This section shows how the matching techniques perform on test cases. However, it's interesting to see how the techniques perform in response to actual speech. Try the Food Dialogue Matcher Playground button to test out the persistent matching. Use the Matching Preferences menu option to change various settings. When you click the Lookup button, you can say a fruit or vegetable it knows about and the app will report its number of calories.

## MULTI-PART COMMANDS

The techniques described thus far assume there is only one command word within a user's utterance to match. Although it complicates things, sometimes it is necessary for an app to accept multiple command words to create more expressive commands. Each command word makes up a part of a multi-part command.

This section discusses the issues involved in making code that matches multiple command words within a single possible utterance and presents some possible solutions. It considers two approaches: ignoring collisions and considering ordering. To illustrate implementing multi-part commands, this section discusses how to implement several example multi-part commands shown in Table 17-1. The example commands contain free text, static, and dynamic words to match.

| VOICE COMMAND | FORM | DESCRIPTION |
|---|---|---|
| Add | Add <new food name> | User speaks “add” and then some free text for the name of the new food to add. |
| Remove | Remove <food name> | User speaks “remove” and then a known food name. |
| Compare | <food name 1> <food name 2> | User speaks two foods and the system reports which food has more calories. |

## Ignoring Potential Collisions

Collisions occur when a word in the user's utterance matches more than one command word. If such collisions are rare for your particular voice command, it is safe to ignore them. For example, if you have a command that requires two parts, “add” and “list,” it is unlikely that the word-spotting algorithm would confuse the two so it is fine for your code to scan the input twice, once for each command word. However, for dynamic words, it is easy to see how a user’s utterance could match more than one. For example, if a user utters “green” he or she might be referring to either “green onion” or “green bean.”

Listing 17-14 shows the implementation for matching “remove.” First the code uses a WordMatcher to match “remove,” then the code uses FtsIndexedFoodDatabase to look up any food. This code assumes that “remove” is not likely to be part of a food word, and thus, will not disrupt the food name lookup.

## LISTING 17-14: Matches remove

```
public Food removeExistingFood(String toMatch)
{
    Food removed = null;
    WordMatcher dc = new WordMatcher("remove");
    String[] tokens = toMatch.split("\\s*");
    if (dc.isIn(tokens) && tokens.length > 1)
    {
        FtsIndexedFoodDatabase food =
            FtsIndexedFoodDatabase.getInstance(null);
        List<MatchedFood> match =
            food.retrieveBestMatch(toMatch, false, true, false);
        if (match.size() > 0)
        {
            Food toRemove = match.get(0).getFood();
            Log.d(TAG, "matched remove " + toRemove);
        }
    }
}
