additional control, you can also combine them with distance selections to build up very powerful constraints on your searches.

# 10.2.5 Weighting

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
</document>
```