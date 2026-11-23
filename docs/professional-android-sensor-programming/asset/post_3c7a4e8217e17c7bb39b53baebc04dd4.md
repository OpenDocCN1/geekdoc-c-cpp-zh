
### LISTING 17-3 (continued)

```java
/**
 * run the stemmer from Lucene
 */
private static String stem(String word) {
    EnglishStemmer stemmer = new EnglishStemmer();
    stemmer.setCurrent(word);
    boolean result = stemmer.stem();
    if (!result) {
        return word;
    }
    return stemmer.getCurrent();
}
```

Stemming helps an app match words even when the recognizer makes a mistake and recognizes a different form of the desired words. For example, if the recognizer recognizes a singular verb, using a stemmer allows an app to match the recognized singular form with the plural form. Another kind of mistake the recognizer can make is to recognize a word that sounds like the word the user said instead of the actual word. To match words in such cases, an app needs to use phonetic indexing.

## Phonetic Indexing

Phonetic indexing allows your app to determine word similarity based on how the words sound instead of what characters they have. Phonetic indexing is particularly applicable to processing recognizer results because when the recognizer fails to precisely understand what the user says, it often returns words that sound like the word the user said instead. For example, if the user tries to say "apple," but the recognizer makes a mistake and recognizes "appeal" instead, phonetic indexing would allow your app to still match "apple" with "appeal."

There is a suite of algorithms that perform phonetic indexing in various ways. You can find implementations at http://commons.apache.org/codec/ and www.tangent.biz/en/products/phonetix/index.html. Apache's implementation has the following phonetic matching algorithms: Soundex, RefinedSoundex, Metaphone, DoubleMetaphone, and Caverphone. Phonetix has alternate implementations. The implementations are somewhat language dependent, and all are rule-based.

Soundex is the simplest phonetic indexing algorithm. Other algorithms are more complicated and came after Soundex was developed. This section explains Soundex to give you a sense for how these algorithms work.

Soundex was designed to help compare names for the U.S. census, but it can also help to compare any two strings. The algorithm reduces any string to a four-character code consisting of a letter followed by three numerical digits. You can find more details here: www.archives.gov/research/census/soundex.html.

Soundex executes the following rules to compute a code:

- 1. The first letter is the first letter of the string.
- 2. Replace the remaining letters with the letter-to-number mapping shown here, ignoring a, e, h, i, o, u, w, and y:
  - 1: B, F, P, V
  - 2: C, G, J, K, Q, S, X, Z
  - 3: D, T
  - 4: L
  - 5: M, N
  - 6: R
- 3. Treat double letters as one letter. For example, "ss" would be 2.
- 4. Include only one code if two side-by-side letters have the same code.
- 5. Use the code for the first consonant if two consonants with the same code are separated by "H" or "W".
- 6. Use the code for the second consonant if two consonants with the same code are separated by a vowel.
- 7. Stop when there is one letter and three numbers. If the final code has fewer than three numbers, add additional 0s until there are three numbers.

You can tweak the Soundex algorithm to increase the number of matches in exchange for increased false matches. For example, you may decide to report a match if the Soundex code only partially overlaps by one or more characters. Another possibility is to compute the variable-length Soundex codes by not stopping after computing a four-character code.

For example, tweaking helps match the word "cumin" with "human." The Soundex code for cumin is C550 and the Soundex code for human is H550. If code drops the first letter of the Soundex code, it can match the two words.

Listing 17-4 shows a modified SoundsLikeWordMatcher to utilize Apache Commons Codec to compare based on Soundex codes.

## LISTING 17-4: WordMatcher variation that uses Soundex comparisons

```java
import org.apache.commons.codec.language.Soundex;
public class SoundsLikeWordMatcher extends WordMatcher
{
   protected static Soundex soundex;

   static
   {
      soundex = new Soundex();
   }

   public SoundsLikeWordMatcher(String... wordsIn)
   {
       this(Arrays.asList(wordsIn));
   }

   public SoundsLikeWordMatcher(List<String> wordsIn)
   {
       super(encode(wordsIn));
   }

   @Override
   public boolean isIn(String word)
   {
       return super.isIn(encode(word));
   }

   protected static List<String> encode(List<String> input)
   {
       List<String> encoded = new ArrayList<String>();
       for (String in : input)
           encoded.add(encode(in));
       return encoded;
   }

   private static String encode(String in)
   {
       return soundex.encode(in);
   }
}
```

Listing 17-5 shows code that tests SoundsLikeWordMatcher. The tests show that Soundex allows the code to determine that the homophones for beat, faint, and thyme sound the same.

## LISTING 17-5: Test code for SoundsLikeMatcher

```java
public class TestSoundsLikeWordMatcher extends TestCase
{
    public void testSoundsLikeMatcher()
    {
        SoundsLikeWordMatcher wd =
            new SoundsLikeWordMatcher("beat", "faint", "thyme");
        assertTrue(wd.isIn("beat"));
        assertTrue(wd.isIn("faint"));
        assertTrue(wd.isIn("thyme"));
        assertTrue(wd.isIn("beet"));
        assertTrue(wd.isIn("feint"));
        assertTrue(wd.isIn("time"));
        assertFalse(wd.isIn("thy"));
        assertFalse(wd.isIn("trine"));
    }
}
```

Listing 17-6 shows an extension that allows for partial matches needed to more easily recognize "cumin" using Soundex.

## LISTING 17-6: Allows for partial matches if two words sound alike

```java
public class SoundsLikeThresholdWordMatcher extends SoundsLikeWordMatcher
{
    private int minimumCharactersSame;
    public SoundsLikeThresholdWordMatcher(int minimumCharactersSame,
    String... wordsIn)
    {
    super(wordsIn);
    this.minimumCharactersSame = minimumCharactersSame;
    }
    @Override
    public boolean isIn(String wordCheck)
    {
    boolean in = false;
    String compareTo = soundex.encode(wordCheck);
    for (String word : getWords())
    {
    if (sameEncodedString(word, compareTo))
    {
    in = true;
    break;
    }
    }
    return in;
    }
    private boolean sameEncodedString(String s1, String s2)
    {
    int numSame = 0;
    for (int i = 0; i < s1.length(); i++)
    {
    char c1 = s1.charAt(i);
    char c2 = s2.charAt(i);
    if (c1 == c2)
    {
    numSame++;
    }
    }
    return (numSame >= minimumCharactersSame);
    }
}
```

## TRY THIS

The Try Speech button provides a playground where you can experiment with speech recognition. Select or type in some words, click Speak, and view the recognition results. The app marks any successful matches in the right column.

Can you succeed in getting the recognizer to recognize "cumin" or "cumin seeds"?

You can also change various parameters by clicking "speech parameters" within the menu. Change the Matching Method to Phonetic or Stem, and retry speaking. Does this improve the matches?

The menu also contains a Compute Index option that allows you to view the Soundex code and stem for any word.

## MATCHING COMMAND WORDS IN PERSISTENT STORAGE

Sometimes voice commands contain dynamic words stored in persistent storage. If the list of words in the command is small enough to fit in memory, you can use an in-memory approach; such as a WordMatcher. Otherwise, your app must query the persistent storage and rely on it to index and match the words.

This section explores using two persistent storage mechanisms: Android's SQLite database, and Lucene, a text search engine. Using the SQLite database is convenient for Android because it is a part of the Android operating system and an app may have its data stored in it for other purposes. By using the Full Text Search (FTS) option, you can add a search capability that you can use for matching.

Lucene is a search engine that has slightly different features than FTS, and accomplishes the same goal. If your app can handle the complexity of maintaining a Lucene index of the command words, it may be a better option. Lucene has more configuration options and also allows you to scale across multiple languages.

## SQLite Full Text Search

FTS allows your app to search all the text within its SQLite database. You can use FTS to find the best match between a user's utterance and one or more columns in your database. This section shows you how to create an FTS index and then how to best query it for matching users' utterances.

Android's SQLite database supports FTS, but to use it you need to first create a VIRTUAL TABLE. Listing 17-7 shows how to create such a table. The code creates a table with two fields: a text field for a food name indexed by a Porter stemmer and a numerical calorie field.
