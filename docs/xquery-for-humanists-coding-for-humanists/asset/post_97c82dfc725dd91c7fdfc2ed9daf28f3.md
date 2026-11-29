
Closely related to distance selection is *scope selection*. The scope selection allows you to specify whether you'd like the matched items to be within the same or different sentences or paragraphs. The four options for making a scope selection are *same sentence*, *different sentence*, *same paragraph*, and *different paragraph*. Imagine that you want to look for occurrences of "Hobbes" and "Rawls" in the same sentence. You'd write: `$text contains text "Rawls" ftand "Hobbes" same sentence.`

The scope selection can also help you to disambiguate terms. There were, for example, two prominent intellectual figures with the name "Kohlbrugge" in Dutch history—one was a theologian and the other a naturalist. If you aim to search for the first but not the second, you might write a search that requires the presence of "Kohlbrugge" and "theology" in the same paragraph, but not "naturalist": `$text contains text ("Kohlbrugge" ftand "theologian" ftand ftnot "naturalist") same paragraph.`

The final positional filter we'll look at is *window selection*. Window selection allows you to open a window around your matches. By controlling the size of the window, you can specify how close the matched items must be to one another. In most cases, window selections function similarly to distance selections, but with a streamlined syntax. Let's rewrite our search above for "wink" and "light" using a window selection.

```
$poem contains text ("light" ftand "wink") window 6 words
```

A more natural way to write this expression, however, would be to search for instances of "light" and "wink" within a window of a sentence. Like a scope selection, you can specify your unit of comparison as *words*, *sentences*, or *paragraphs*. We could redo the expression as follows:

```
$poem contains text ("light" ftand "wink") window 1 sentences
```

This expression returns `true()`, as expected. As we see, window selections provide an easy way to search for related terms. If you need additional control, you can also combine them with distance selections to build up very powerful constraints on your searches.

## 10.2.5 Weighting

In our discussion of scoring above, we stated that a one-page document with a single occurrence of the query term has a greater relevance than a hundred-page document with ten occurrences. What if that single occurrence were in a footnote, but the hundred-page document had a hit in its title, or in several section titles? This would weight our judgment in favor of the longer document. Such a feat might be difficult if the corpus were a collection of PDF documents where there is often little structural distinction between different parts of the text, but if your document is in an XML format like TEI, you have ample structural cues about the different parts of a text, and XPath lets you easily select titles or footnotes. XQuery Full Text leverages this option and lets you weight your searches by XPath expressions.

To give greater weight to a portion of a contains text expression, add a weight declaration followed by a numerical value to be used as a multiplier on the item's base score. For example, title contains text ("Taipei" weight (2)) would double the score of a hit whose <title> element contained the term "Taipei".

The following example applies this idea to two archival documents, which we imagine are part of a larger collection of documents that we are searching for just those related to Taipei. We will give greater weight to articles with "Taipei" in the title than just in the body, with a multiplier of 10:

```
let $documents :=
<documents>
<document>
<title>The Secretary of State to the Consul at
Taipei (Edgar)</title>
<body>88. Urtel 150 May 6. Dept notes ur statement
"question being asked locally" etc. Pls identify
persons raising this question.</body>
</document>
<document>
<title>The Ambassador in China (Stuart) to the
Secretary of State</title>
<body>539. Col. Dau returned from Taipei (Embtel
500, Mar. 9) Mar. 11 and his view situation
telegraphed War Department with request
information be transmitted to State
Department.</body>
</document>
</documents>
```

```
let $query-term := "Taipei"
for $document score $score in $documents/document
[
    title contains text (($query-term) weight (10))
    or
    body contains text (($query-term))
]
order by $score descending
return <hit score="{ fn:format-number($score, '0.00') }">
{ $document/title }</hit>
```

The results are as follows:

```
<hit score="0.79">
<title>The Secretary of State to the Consul at Taipei
(Edgar)</title>
</hit>
<hit score="0.03">
<title>The Ambassador in China (Stuart) to the
Secretary of State</title>
</hit>
```

Without the additional weighting, the first article will only have a score of 0.08, which still gives it an edge over the second. But the additional weight given to the title would certainly rocket the first article to the top of a large set of documents on this topic.

Now that we’ve explored weighting, we need to turn to a final topic in our exploration of XQuery Full Text, namely, match options.

## 10.2.6 Match Options

Earlier in this chapter, we noted that XQuery Full Text is case-insensitive whereas substring searches are case-sensitive. We also implied that the built-in features of XQuery Full Text relieve you of the need to employ regular expressions special characters, which need to be treated with care or “escaped” if you want to use them literally. However, there’s more to be said on the subject. In this subsection, we’ll explore the options for fine-tuning matches in XQuery Full Text—the match options. We’ll see that we can change the defaults, making searches sensitive to differences in case. We can also introduce wildcards to searches, ignore stop words, and even search for stemmed words in certain languages. Altogether, there are seven match options in XQuery Full Text. The recommendation also provides a mechanism for XQuery processors to introduce implementation-specific options, so you should find information about additional match options in the documentation of your specific processor.

Let’s start with one of the simplest match options just to get used to the syntax. The case option allows you to specify how you want your search to handle differences in case. Like all options, the case option defaults to a certain kind of search—namely, to case insensitivity. However, we can easily switch that default to case sensitivity.

```
"Have you read The Crimson Petal and the White?"
contains text "crimson petal" using case sensitive
```

This expression now returns false() because the search text contains only the upper-case tokens “Crimson Petal” and we used lower-case tokens in our search. The choices available for case are case insensitive, case sensitive, lowercase, and uppercase. The first two are self-explanatory, but the second two require clarification. These options apply fn:lower-case() and fn:upper-case(), respectively, to your search terms before attempting to match the search text. This could be helpful if you want to limit your results only to capitalized versions of the search tokens.

"I said 'STOP SHOUTING!'" contains text "shouting" using uppercase

Using this option can also prevent false positives. Imagine you're looking for examples of "shanghaiing", the practice of forcing unsuspecting sailors onto ships, in nineteenth-century novels. You'd want to tune out references to Shanghai the city in favor of verb forms like "shanghai".

"We boarded a steamship to Shanghai." contains text "shanghai" using lowercase

Generally speaking, the lowercase and uppercase options probably find their best use cases when building search interfaces to your corpus. You can give users the option to switch these kinds of restrictions on and off to gain greater control over their queries.

A closely related match option is the diacritics option. There are just two options available: diacritics insensitive and diacritics sensitive. XQuery Full Text defaults to insensitivity when it comes to diacritics. So, this expression returns `true()`: "Félix Guattari was a co-author of Anti-Oedipus" contains text "Felix", but this expression returns `false()`: "Félix Guattari was a co-author of Anti-Oedipus" contains text "Felix" using diacritics sensitive. Like all default match options, you can also add using diacritics insensitive if you want to make your matching options explicit.

A third match option is the wildcard option. Wildcards allow you to match tokens and phrases even if you're lacking certain information or you want to capture multiple forms of words. When you conduct a search with the wildcard option, you can use a period (.) to indicate a single wildcard character. If you'd like to count both the American and British spelling of "analyze" as matches, you can use the period to indicate your indifference to its "s" or "z" orthography: "Shall we analyse this text?" contains text "analye." using wildcards.

There are also several qualifiers you can draw on to specify your matching criteria more precisely. A question mark (?) after a period indicates that the wildcard character is optional. This is helpful when
