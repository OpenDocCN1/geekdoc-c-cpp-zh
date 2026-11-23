# LISTING 17-10 (continued)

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

# LISTING 17-11: Builds a Food index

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
}
```