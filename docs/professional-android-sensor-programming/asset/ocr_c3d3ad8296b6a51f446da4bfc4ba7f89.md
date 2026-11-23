# LISTING 17-8 (continued)

```
public void dropTables(SQLiteDatabase db)
{
    db.execSQL("DROP TABLE IF EXISTS " + TABLE_FOOD + ";");
}

public void createTables(SQLiteDatabase db)
{
    db.execSQL("CREATE VIRTUAL TABLE " + TABLE_FOOD
    + " USING fts3(tokenize=porter, " + BaseColumns._ID
    + " INTEGER PRIMARY KEY AUTOINCREMENT, " + COLUMN_FOOD
    + " TEXT, " + COLUMN_CALORIE + " REAL);");
}
}
```

code snippet FtsIndexedFoodDatabase.java

To execute FtsIndexedFoodDatabase, an app needs to implement a receiveWhatWasHeard() method that queries the database with each potential recognition until it finds a match or fails. Listing 17-9 shows the necessary code.

# LISTING 17-9: Use FTS to match a food query

```
protected void receiveWhatWasHeard(List<String> heard,
    float[] confidenceScores)
{
    FtsIndexedFoodDatabase food = FtsIndexedFoodDatabase.getInstance(this);
    for (String said : heard)
    {
        if (food.retrieveBestMatch(said).size() > 0)
        {
            Log.d(TAG, "heard a food");
            break;
        }
    }
}
```

As this section showed, FTS is a useful tool for matching speech recognition results. It has a stemmer and different query options that allow it to flexibly match possible user utterances with values within a SQLite database. However, it is not the only persistent storage mechanism available. The next section describes Lucene, a search engine library that was built specifically for searching and ranking text, and is of particular use for matching.

# Word Searching with Lucene

FTS provides a search capability for a SQLite database, but it is somewhat limited in its indexing and searching capabilities. In contrast, Lucene is a search engine library that was specifically