With all these different ways of creating and concatenating strings, what further need is there for string constructors? With the methods above, problems could arise when you need to produce strings that are actually lines of code in other programming languages. Some languages use characters that must be escaped in XQuery because they have some reserved meaning when used in XQuery. Let's take an example from Turtle, a syntax for representing RDF triples, the basic building blocks of the semantic web. Don't worry if you don't know anything about Turtle. We're just using its syntax for the sake of example. The same principle applies to languages like JavaScript or encodings like JSON.

```
@prefix foaf: <http://xmlns.com/foaf/0.1/> .

_:xqywg a foaf:Group ;
    foaf:name "XQuery Working Group" .
```

The example above represents two RDF triples using Turtle syntax. Setting aside its meaning for the moment, let's imagine we wanted to create this string in XQuery. Can we just surround it with quotation marks? Maybe, but what about the quotation marks that are already in this string? If we surround the string with double quotation marks, an XQuery processor would raise an error because the first of the string's own quotation marks would serve to terminate the string, and the remaining characters are not a valid XQuery expression. In other words, XQuery already uses quotation marks, reserving them to delimit strings. How can we work around this constraint?

In previous chapters, we have seen various options for handling special characters. In this case, we could switch the other pair of quotation marks from double (") to single ('). This would effectively prevent the string from terminating prematurely. Another technique is escaping. If our string had used an ampersand (&), another reserved character, we could escape it, turning each ampersand into its character entity, &amp;. Finally, you can also put two single or double quotation marks next to one another to keep them from being interpreted as string delimiters. For instance, doubling up the double quotation marks in this string "Is "To be or not to be?"" the right quotation?" renders them as Is "To be or