
```
`<l>Till its pride is over-plain;</l>
<l>Light, that never makes you wink;</l>
<l>Memory, that gives no pain;</l>
<l>Love, when, so, you're loved again.</l>
<l>What's the best thing in the world?</l>
<l>--Something out of it, I think.</l>
</body>
</text>
</TEI>
```

In our sample Full Text expressions, we'll assume that we've bound this poem to the variable $poem. With those preliminaries out of the way, let's get started with our first Full Text expressions.

As mentioned, the primary construct in XQuery Full Text is the contains text operator. (This is different from the far more limited fn:contains() function, described in the section above on searching substrings.) A contains text expression asks whether a string on the left contains the query term(s) on the right. At its simplest, we can ask whether any line elements in the poem above contain the term "Memory." with this expression: $poem contains text "Memory". This expression returns a boolean, not the line that contains the word in question. If we want to return the line, we could rewrite this contains text expression as a where clause in a FLWOR expression:

```
xquery version "3.1";
declare namespace tei="http://www.tei-c.org/ns/1.0";
let $lines := $poem/tei:text/tei:body/tei:l
for $line in $lines
where $line contains text "Memory"
return $line
```

This expression returns the line with "Memory": <l>Memory, that gives no pain;</l>. Since contains text expressions return booleans, they work very effectively as filters in where clauses or predicates, so this is a very common pattern. We could have written the expression above as the following path expression: $lines[. contains text "Memory"]. The form you choose depends on your scenario, though it's probably clearer to combine contains text expressions with where clauses or predicates when you're writing complex searches. We'll follow that practice in this chapter.

## 10.2.1 Scoring

Imagine you are searching a large corpus of texts for the occurrence of a word. What order would you like the results to appear in? Perhaps your texts have some conventional ordering, such as chapter or verse, or dates of publication. But what if you wanted the best results—the most relevant search hits—to appear on top, so that you could review these before the less relevant ones? This turns out to be a tricky request. Let's look at a simple example to illustrate why. Take two documents: the first mentions a search term ten times, the second only once; the first document is a hundred pages long, and the second is only one. The instance in the second document should probably have a higher relevance. Why? Because compared to the overall length of the document, the search term has a much higher frequency: once per page versus once every ten pages; the latter has a higher density of relevant content. This method is one of the fundamental measures of relevance in the field of text search: it computes a relevance score for a given search result by comparing the number of occurrences of the search terms in any document to the document's length, relative to the rest of the set of search results. Like any good full-text search tool, XQuery Full Text relieves you of the burden of calculating this score and simply provides you with the score for each result so that you can use it in sorting your results.

If we had a corpus of poems, we could search for instances of terms and return them in order of relevance, greatest to least, using the score operator, which binds the score for each iteration of the FLWOR to the variable of your choice (in the following example, we call it $score). If we try it out on our single poem above, searching for instances of "best", we can get a sense of what the result might look like:

```
xquery version "3.1";

declare namespace tei="http://www.tei-c.org/ns/1.0";

let $lines := $poem/tei:text/tei:body/tei:l
for $line score $score in $lines[. contains text "best"]
order by $score descending
return $line
transform with
{ insert node attribute score { $score } into . }
```

The score is presented as a number between 0 and 1, so according to our order by clause, the lines with the largest score are presented first. In this example, however, the scores are identical because the lines that contain our search result are identical.

For a small corpus, scoring might not be necessary, but past a certain size, it becomes essential for providing users with the (likely) most relevant results to examine first.

## 10.2.2 Any-All Options

Let's move beyond searching for known phrases, which we could easily find with substring functions or regular expressions. What if we want to search for any among a number of words? For instance, does this poem contain a line with either “happiness,” “joy,” or “pleasure”? Here we can avail ourselves of the awkwardly named “FTAnyAllOption”—the full-text any-all-option—to indicate we’d be happy if any of these terms match.

```
xquery version "3.1";

declare namespace tei="http://www.tei-c.org/ns/1.0";

let $lines := $poem/tei:text/tei:body/tei:l
for $line in $lines
where $line contains text { "happiness", "joy",
"pleasure" } any
return $line
```

We put the three search terms inside a set of curly braces and add the `any` option keyword at the end. (The curly braces are only optional when you're searching for a single value; this is why we did not use them when searching for only "Memory".) The query results "Pleasure, not in haste to end.". The `any` option is the default, so specifying with this keyword is optional.

Other alternative options are `all`, `phrase`, `any word`, and `all words`. The first requires all of the supplied words to be present. Changing the `where` clause above to read `$line contains text {"truth", "pleasure", "beauty"}` all produces no results since no single line contains all those words.

The other three options require a little explanation. The `phrase` option combines the tokens into a single phrase. In this case, order matters. If you search for `$line contains text {"makes", "you", "wink"} phrase`, you'll get the line "Light, that never makes you wink," but you'll get no results if you change the order of these words. By contrast, if you change the expression to `$line contains text {"makes", "wink", "you"} all words`, you'll still get the line in question. Finally, the `any word` option will take a phrase, break it into word tokens, then search for any use of those words. This option could bring back more results than you expect. If you try, `$line contains text {"makes you sneeze"} any word`, you'll receive the line above but also "Love, when, so, you're loved again." because it contains a form of the word "you".

If you're wondering about the difference between `all` and `any`, on the one hand, and `all words` and `any word`, on the other, it basically comes down to what kind of information you're supplying for the search. If you have a sequence of strings and want to know if any or all of them match, then use `all` or `any`. If you want to find out whether any words in a sentence or other kind of phrase match, then use `all words` or `any word`. So, just to be clear, use `all` to find out whether any line (<l>) element in our poem satisfies all the strings in the sequence "love", "when", "loved", and use `all words` when asking whether any line contains all of the words in "love when loved", though not necessarily in that order. If order matters, then use `phrase` to search for those words as a phrase.

## 10.2.3 Cardinality

You can also specify the *cardinality* of your searches. That is, you might want to know not only whether a token (or set of tokens) appears in a line, but also how many times that token occurs. The cardinality selection option in XQuery Full Text provides this functionality. The cardinality selection allows you to indicate how many times a given term (or sequence of terms) must appear in a match.

A cardinality selection starts with the phrase *occurs* followed by a range indicator. The permissible ranges are *exactly*, *at least*, *at most* and *from...to...*. It ends with the word *times*.

Here are a couple of simple examples before we try out something a little more complex. We'll assume that we've bound the children's tongue-twister below to `$shells`.

```
xquery
let $shells :=
"She sells sea-shells on the sea-shore.
The shells she sells are sea-shells, I'm sure.
For if she sells sea-shells on the sea-shore
Then I'm sure she sells sea-shore shells."
return $shells
```

To test whether "shells" appears at least two times in this ditty, we'd change the *return* clause to `$shells contains text "shells" occurs at least 2 times`. The expression will return *true*(). If, however, we change the *return* clause to `$shells contains text "shells" occurs exactly 2 times`, the expression would return *false*() because the term makes more than two appearances. We'd run into the same problem with *at most 2 times*. We could specify a range of acceptable occurrences by making the return clause read: `$shells contains text "shells" occurs from 2 to 6 times`. Since the term appears five times in this text, it falls within the range of this *contains text* expression and thus returns *true*().

Here's a more complex example. Returning to our poem example above, let's find lines that mention the names of months at least two times. In this case, we bind a sequence of names (months) to the variable `$months` and pass that variable in to our *contains text* expression with a cardinality
